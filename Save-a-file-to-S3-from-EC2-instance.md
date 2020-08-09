```sh
[ec2-user@ip-172-31-38-189 ~]$ aws configure 
AWS Access Key ID [****************TEPN]: <Access Key>
AWS Secret Access Key [None]: <Secret Access Key>
Default region name [None]: 
Default output format [None]: 
```
show the list of S3
```sh
[ec2-user@ip-172-31-38-189 ~]$ aws s3 ls
2020-08-08 09:38:59 udemy-admin-log-20200808
[ec2-user@ip-172-31-38-189 ~]$ ls
```
create a file 
```sh
[ec2-user@ip-172-31-38-189 ~]$ echo "hello kaya" > hello.txt
[ec2-user@ip-172-31-38-189 ~]$ ls
hello.txt
```
Copy hello.txt to S3 named as `udemy-admin-log-20200808`
```sh
[ec2-user@ip-172-31-38-189 ~]$ aws s3 cp hello.txt s3://udemy-admin-log-20200808
upload: ./hello.txt to s3://udemy-admin-log-20200808/hello.txt    
```