## Data reconciliation between data on WIP_DIR and database



### Files on S3


In order to run the python script below,

1. 
add the AWS IAM user API (set in https://console.aws.amazon.com/)
```bash
aws configure  ## requires awscli to be installed
export AWS_PROFILE=production-projectofficer
```
2.
copy the content of https://github.com/aodn/cloud-deploy/blob/master/sample-config/aws/config_projectofficer into ```~/.aws/config```

3.

The following code will write a list of files available on S3
```python
import boto3

s3 = boto3.resource('s3')
my_bucket = s3.Bucket('imos-data')

s3_obj = []
for object in my_bucket.objects.filter(Prefix='IMOS/Argo/dac'):
    s3_obj.append(object.key)

with open('/tmp/argo_reconciliation_s3.list', 'a') as f:
    for l in s3_obj:
        f.write('%s\n' % l)
```

### Files in the $WIP_DIR

```bash
find  $WIP_DIR/Argo/dac/ -type f > /tmp/argo_reconciliation_wip.list
# or
# fd -t f -e nc . $WIP_DIR/Argo/dac/ > /tmp/argo_reconciliation_wip.list
```

### Files harvested in the DB
This will list all the files available on the database
```psql
\o /tmp/argo_reconciliation_db_profile_map.list
\t on
SELECT url from argo.argo_profile_map;
```

### To create a reconciliation manifest file 

After following the two points above, and making sure the lines start with the same folder structure, it is possible to create a manifest file of files to be added and to be removed with the following commands:
```bash
cd /tmp
# clean DB file output 
sed -i -e 's!\.nc.*|!.nc!g' argo_reconciliation_db_profile_map.list;
sed -i -e 's!| !!g' argo_reconciliation_db_profile_map.list;
sed -i -e 's!|^#.*#$!!g' argo_reconciliation_db_profile_map.list;
grep --only-matching ".*\.nc$" argo_reconciliation_db_profile_map.list > argo_reconciliation_db_profile_map.list2;
mv -f argo_reconciliation_db_profile_map.list2 argo_reconciliation_db_profile_map.list;
# probably better to still check manually

sort -u -o argo_reconciliation_wip.list.sort argo_reconciliation_wip.list ;
sort -u -o argo_reconciliation_db_profile_map.list.sort argo_reconciliation_db_profile_map.list ;

# make files similar
sed -i -e 's!IMOS/Argo/dac/!!' argo_reconciliation_db_profile_map.list.sort;
sed -i -e 's!/mnt/wip/Argo/dac/!!' argo_reconciliation_wip.list.sort;

# find differences # this part seems to break on 10-aws (better to do it on local machine)
grep -F -vf argo_reconciliation_wip.list.sort argo_reconciliation_db_profile_map.list.sort  > toremove;
grep -F -vf argo_reconciliation_db_profile_map.list.sort argo_reconciliation_wip.list.sort >  toadd;

# create rsync type file to be read by pipeline v2
sed -ie 's#^#>f+++++++++ #g' toadd;    ## WARNING strictly 1 space
sed -ie 's#^#*deleting   #g' toremove; ## WARNING strictly 3 spaces after the deleting part


# remove simplified profiles starting with S*.nc
grep -v "/S.*\.nc$" toadd > toadd2;
mv -f toadd2 toadd

# only keep profiles to harvest. not required but can be useful
# grep -E ".*profiles.*\.nc$" toadd > toadd2
# mv -f toadd2 toadd

# create manifest files
split -d -l1024 toadd argo_to_add --additional-suffix=.rsync_manifest;
split -d -l1024 toremove argo_to_remove --additional-suffix=.rsync_manifest;

# check the manifest files
cat argo_to_remove* | wc -l
cat argo_to_add* | wc -l

# push file to incoming
chmod 664 argo_to_add* argo_to_remove*
scp argo_to_add* pipeline-prod-aws-syd:/mnt/ebs/incoming/Argo;
scp argo_to_remove* pipeline-prod-aws-syd:/mnt/ebs/incoming/Argo;

```
### Files indexed but not harvested 
This will list all the files which were indexed but not harvested ! All the files from this output should be put in a manifest file
```psql
SELECT * FROM (                                                                                                                                                                                                                            
WITH tab_indexed as (SELECT id, url FROM argo.indexed_file WHERE url LIKE '%/%profiles%.nc' AND NOT EXISTS ( SELECT file_id FROM argo.profile_metadata WHERE profile_metadata.file_id = indexed_file.id))                                  
SELECT id, url, SUBSTRING(url, 'dac/.*/([0-9].*)/profiles') AS plat_num FROM tab_indexed                                                                                                                                                   
GROUP BY id, url) tab                                                                                                                                                                                                                      
WHERE plat_num IN (SELECT australian_floats.platform_number FROM argo.australian_floats) AND id IN (SELECT id FROM argo.indexed_file WHERE NOT deleted)       
;
```

### How to generate a manifest file to force the re-harvest of files which exist in the ```$WIP_DIR/Argo/dac```
```>f+++++++  ``` 