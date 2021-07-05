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
sort argo_reconciliation_wip.list > argo_reconciliation_wip.list.sort;
sort argo_reconciliation_db_profile_map.list > argo_reconciliation_db_profile_map.list.sort;

# make files similar
sed -i -e 's!IMOS/Argo/dac/!!' argo_reconciliation_db_profile_map.list.sort
sed -i -e 's!/mnt/wip/Argo/dac/!!' argo_reconciliation_wip.list.sort

# find differences
grep -F -vf argo_reconciliation_wip.list.sort argo_reconciliation_db_profile_map.list.sort  > toremove;
grep -F -vf argo_reconciliation_db_profile_map.list.sort argo_reconciliation_wip.list.sort >  toadd;

# create rsync type file to be read by pipeline v2
sed -ie 's#^#>f+++++++++ #g' toadd;
sed -ie 's#^#*deleting    #g' toremove;

cat toadd | uniq > toadd;
cat toremove | uniq > toremove;

# remove simplified profiles starting with S*.nc
grep -v "/S.*\.nc$" toadd > toadd;

# create manifest file
# cat toremove toadd | uniq > argo_rsync.reconciliation.rsync_manifest;

# or split them
split -d -l1024 toadd argo_to_add --additional-suffix=.rsync_manifest;
split -d -l1024 toremove argo_to_remove --additional-suffix=.rsync_manifest;

# push file to incoming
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