Under **aws/** directory is a json file containing a cloud formation to spin up EC2 instances for CIL. 


The AMI images used are the Centos 7 images: https://aws.amazon.com/marketplace/pp/B00O7WM7QW which has an owner id of **679593333241** and at the time of this writing the image name is:

CentOS Linux 7 x86_64 HVM EBS 1708_11.01-b7ee8a69-ee97-4a49-9e68-afaee216db2e-ami-95096eef.4

```Bash
#! /usr/bin/env python

import sys
import boto3

centos_owner = '679593333241'

owner = '898082745236'
ami_name = 'Deep Learning AMI with Source Code v2.0'
if len(sys.argv) == 3:
  print '3 args: ' + str(sys.argv)
  owner = sys.argv[1]
  ami_name = sys.argv[2]

# Test S3

ec2 = boto3.client('ec2')

# Retrieves all regions/endpoints that work with EC2
response = ec2.describe_regions()
# print('Regions:', response['Regions'][0]['RegionName'])

for region in response['Regions']:
  rname = region['RegionName']

  ec2 = boto3.client('ec2', region_name=rname)
 
  resp = ec2.describe_images(Owners=[owner],
                           Filters=[{'Name': 'name',
                                     'Values': [ami_name]}])
  for image in resp['Images']:
    sys.stdout.write('  "' + rname + '"    : { "AMI" : "')
    sys.stdout.write(image['ImageId'] + '"}\n')
```


```Bash
./get_ami_mapping.py 679593333241 "CentOS Linux 7 x86_64 HVM EBS 1708_11.01-b7ee8a69-ee97-4a49-9e68-afaee216db2e-ami-95096eef.4"
```