## List recursively objects on S3 using AWS api and python
This method is really fast as it uses the Amazon api.
The following code can be run on 10-aws-syd with ipython

(note that boto3 python package is not currently installed on the production environment)

```python
import boto3

s3 = boto3.resource('s3')
my_bucket = s3.Bucket('imos-data')

s3_obj = []
for object in my_bucket.objects.filter(Prefix='CSIRO'):
    s3_obj.append(object.key)
```



