When creating and uploading tar.gz file to S3 bucket, follow the instruction here.

1. Creating tar.gz file is performed on linux machine, and use aws cli to upload the file to S3 bucket.
2. Command to create tar.gz file
```tar -czvf AWI_03W_113060_003.tar.gz AWI_03W_113060_003```
3. Upload to S3 bucket. Replace destination location appropriately.
```aws s3 cp AWI_03W_113060_003.tar.gz s3://ciroh-ua-ngen-data/AWI-003/```
4. Getting tar.gz file from S3 bucket
```wget --no-parent https://ciroh-ua-ngen-data.s3.us-east-2.amazonaws.com/AWI-003/AWI_03W_113060_003.tar.gz```
5. Untar tar.gz file
```tar -xf AWI_03W_113060_003.tar.gz```
