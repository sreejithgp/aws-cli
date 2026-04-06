# AWS CLI Commands Reference

A collection of commonly used AWS CLI commands for managing EC2, ECS, S3, and IAM resources.

## Table of Contents

- [IAM](#iam)
- [EC2 Key Pairs](#ec2-key-pairs)
- [EC2 Security Groups](#ec2-security-groups)
- [EC2 Instances](#ec2-instances)
- [ECS Clusters](#ecs-clusters)
- [ECS Container Instances](#ecs-container-instances)
- [S3](#s3)

## IAM

List all IAM users:
```bash
aws iam list-users
```

## EC2 Key Pairs

Create a new key pair:
```bash
aws ec2 create-key-pair --key-name aws-sreejith --query 'KeyMaterial' --output text > ~/.ssh/aws-sreejith.pem
```

Describe a key pair:
```bash
aws ec2 describe-key-pairs --key-name aws-sreejith.pem
```

Delete a key pair:
```bash
aws ec2 delete-key-pair --key-name aws-sreejith.pem
```

## EC2 Security Groups

Create a security group:
```bash
aws ec2 create-security-group --group-name sreejith_SG_useast1 --description 'Security group for sreejith and us east 1'
```

Describe a security group:
```bash
aws ec2 describe-security-groups --group-id sg-324324
```

Add SSH ingress rule:
```bash
aws ec2 authorize-security-group-ingress --group-id sg-234324 --protocol tcp --port 22 --cidr 0.0.0.0/0
```

Add PostgreSQL ingress rule with source security group:
```bash
aws ec2 authorize-security-group-ingress --group-id sg-234324 --protocol tcp --port 5432 --cidr 0.0.0.0/0 --source-group sg-234324
```

Delete a security group:
```bash
aws ec2 delete-security-group --group-id sg-234234
```

## EC2 Instances

Launch an ECS-optimized instance:
```bash
aws ec2 run-instances --image-id ami-2b3b6041 --count 1 --instance-type t2.micro --iam-instance-profile Name=ecsInstanceRole --key-name aws-sreejith --security-group-id sg-324234 --user-data file://copy-ecs-config-to-s3
```

Check instance status:
```bash
aws ec2 describe-instance-status --instance-id i-234234
```

Terminate an instance:
```bash
aws ec2 terminate-instances --instance-ids i-324234
```

## ECS Clusters

Create a cluster:
```bash
aws ecs create-cluster --cluster-name deepdive
```

List all clusters:
```bash
aws ecs list-clusters
```

Describe a cluster:
```bash
aws ecs describe-clusters --clusters deepdive
```

Delete a cluster:
```bash
aws ecs delete-cluster --cluster deepdive
```

## ECS Container Instances

List container instances in a cluster:
```bash
aws ecs list-container-instances --cluster deepdive
```

Describe container instances:
```bash
aws ecs describe-container-instances --cluster deepdive --container-instances container-instance-arms-value
```

## S3

Create a bucket:
```bash
aws s3api create-bucket --bucket sreejithgp_deepdive
```

Upload a file to S3:
```bash
aws s3 cp ecs.config s3://sreejithgp_deepdive/ecs.config
```

List bucket contents:
```bash
aws s3 ls s3://sreejithgp_deepdive
```
