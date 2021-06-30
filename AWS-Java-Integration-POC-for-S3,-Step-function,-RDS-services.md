Welcome to the aws-poc wiki!

### Pre-requisites

- Update your AWS Credentials in local .aws/credentials file
Ref: http://docs.aws.amazon.com/java-sdk/latest/developer-guide/setup-credentials.html

- As part of this AWS - Java Integartion POC, we discuss on performing few S3 operations, Step function operations, RDS SQL operations using Java SDK. So, setup S3 bucket, Step function and RDS database as pre-requisites

### S3 Operations

List S3 Buckets output

![image](https://user-images.githubusercontent.com/67057863/123956768-ae8b8d80-d9c8-11eb-9d1f-310747c0e1bd.png)

Upload File or a String to S3 bucket

![image](https://user-images.githubusercontent.com/67057863/123956943-de3a9580-d9c8-11eb-90e8-b12b4c8ff35d.png)

### Step function Operations

List Step function executions

![image](https://user-images.githubusercontent.com/67057863/123957322-45f0e080-d9c9-11eb-80f9-9c5af447a5c5.png)


Execute Step function

![image](https://user-images.githubusercontent.com/67057863/123957451-6ae55380-d9c9-11eb-8dff-96b85f8db9b0.png)

### RDS Operations

Perform CRUD SQL operations on RDS Table

### Use cases

In Karate Automation test suite, S3/Step function/RDS integration POCs can be used for validation. 
For example ,
1. If an application defined as a Step function, start the application using Execute Step function
2. To upload an application input file to S3 bucket
3. To verify if application processed records successfully by reading status from DB

