# How to set up
- Auto Scale 
— Load Balanced
- Multi AZ
- Multi Region
- Cross Region DNS based Load Balancing 
- Anycast
- Failover 
- Container
- Edge Compute
- Cluster Cache
- Multi Region Cluster Cache
- 99.999999% Availability
- 90% Saving
- Backup & Restore

on NodeNsfwJSAPI - https://github.com/Itzbenz/node-nsfw-js-aws-cdk

# Requirement
- Able to endure shock
- Have an AWS account
- Know tech jargon
- Your weekend
- AWS CLI
- AWS CDK

But first thoughts and prayers to author who browsing Reddit and forgot the CDK is deploying on second region (he burned his billing again)
![image](https://user-images.githubusercontent.com/49940811/194221982-9fd824b1-e084-4c1c-b7be-2d881339a8a9.png)


# Theory

![](https://d2908q01vomqb2.cloudfront.net/fc074d501302eb2b93e2554793fcaf50b3bf7291/2021/04/02/Figure-2.png)

### Backup & Restore
![](https://d2908q01vomqb2.cloudfront.net/fc074d501302eb2b93e2554793fcaf50b3bf7291/2021/04/02/Figure-5.png)

### Multi-site active/active
![](https://d2908q01vomqb2.cloudfront.net/fc074d501302eb2b93e2554793fcaf50b3bf7291/2021/04/02/Figure-8.png)

Note: We don't use DynamoDB, i just stole this image from AWS
## Conclusion
KYS

# Procedure

# EC2 Multi-AZ Auto Scale Load Balanced
![](https://user-images.githubusercontent.com/49940811/193414050-d7b74f45-3113-4597-980f-f3c03c5e5c8a.png)
## CDK
```bash
git clone https://github.com/Itzbenz/node-nsfw-js-aws-cdk.git
cd node-nsfw-js-aws-cdk
npm i
npm run build
cdk deploy
```
don't forget to set the region, use `--region` or `aws configure`

## AWS Console

### VPC
- Setup 3 Tier/Subnets VPC or just 1 private subnet and 1 public subnet with 2 AZ or more
- if you use the 3 subnet configuration, make sure to configure NAT gateway for API Subnet
- Enable IPv6 if you feel fancy
- Create security group for ELB(Load Balancer) allow 80 443 from anywhere
- Create security group for NodeNsfwJs EC2 allow 5656 from ELB Security Group
- Create security group for ElastiCache AKA Redis Cluster allow `redis_port`/6379 from NodeNsfwJs Security Group
- Create security group for EFS allow `efs_port`/2049 from NodeNsfwJs Security Group


### ElastiCache
- Create ElastiCache/Subnet Groups
- Choose the private/"other" subnet from each AZ
![image](https://user-images.githubusercontent.com/49940811/193957329-3ddc38b4-7c26-4b8b-a34f-66a13b00e797.png)
![image](https://user-images.githubusercontent.com/49940811/193957409-5fe93340-9538-4a8e-9725-fa92710ec743.png)
- Create
- Go create Redis cluster
- Enable cluster mode
- Choose existing subnet group and select the subnet group you just created
- Click next
- Enable Encryption at rest (optional)
- Assign the Redis Security Group you created before
- Create
- While this thing loading, we're going to create other stuff

### EFS
- Create file system
- Customize
- Going to leave everything default, go to network access
- Select mount target to private/"other" subnet from each AZ
- Select EFS Security Group you created before
![image](https://user-images.githubusercontent.com/49940811/193958669-929f286d-07bd-4f19-8360-03f342404322.png)
- Create, and copy the file system ID

### Launch Template
- Create EC2/Launch Template
- Name your template
- Select Linux AMI, in this case we're going to select Amazon Linux
- Select instance type to `c6a.large` because others don't have AVX
- Select NodeNsfwJs Security Group
- Go to advanced details/user data and copy this
```bash
 #!/bin/bash
curl --silent --location https://rpm.nodesource.com/setup_16.x | bash -
yum -y install nodejs git gcc-c++ make amazon-efs-utils nfs-utils
node -e "console.log('Running Node.js ' + process.version)"
mkdir /home/ec2-user/NodeNsfwJSAPI
chmod 775 /home/ec2-user/NodeNsfwJSAPI
git clone https://github.com/o7-Fire/NodeNsfwJSAPI.git /home/ec2-user/NodeNsfwJSAPI/
file_system_id_1=YOUR_FILE_SYSTEM_ID
efs_mount_point_1=/home/ec2-user/fs1/
mkdir -p "${efs_mount_point_1}"
mount -t efs -o tls "${file_system_id_1}" "${efs_mount_point_1}"
cd /home/ec2-user/NodeNsfwJSAPI/
touch .env
echo "MAX_CACHE_SIZE=64" >> .env
echo "CACHE_IMAGE_HASH_FILE=/home/ec2-user/fs1/image_cache/" >> .env
echo "REDIS_CLUSTER_CONFIGURATION_ENDPOINT=YOUR_REDIS_CONFIGURATION_ENDPOINT:YOUR_REDIS_PORT" >> .env
npm ci
npm run start
```

### Target Group
- Create EC2/Target Group
- Choose Instances target type
- Set TCP port to 5656
- Create

### Auto Scaling Group
- Create EC2/ASG
- Choose your template 
- if you use 2 subnets configuration, choose public subnet
![image](https://user-images.githubusercontent.com/49940811/193959823-2a86481f-0aeb-49ce-b097-fb5472a41b72.png)

- else use the API subnet
- Attach to an existing load balancer
- Choose from your load balancer target groups and select the target group before
- Set Target tracking scaling policy Average CPU Utilization to 90
- Create ASG

### Elastic Load Balancer
- Create Application Load Balancer
- Internet-Facing
- Dual stack if you enable IPv6 on the VPC
- Select the public subnets

![image](https://user-images.githubusercontent.com/49940811/193960687-43777c5a-5162-46aa-8d89-a585a69911db.png)

- Select ELB Security Group
- Forward 80 to the Target Group
![image](https://user-images.githubusercontent.com/49940811/193960823-6a557ee2-5423-4ad7-a7ff-d228ced86242.png)
```
- Enable HTTPS (Optional)
- Register your domain in Route 53
- Request ACM 
```
![image](https://user-images.githubusercontent.com/49940811/193960994-154da149-087f-49e1-ad27-58c4c79649eb.png)
- Create

# Amazon ECS

## Create cluster
- Choose `EC2 Linux + Networking` because AVX
- Select `spot` to get 90% saving and select lowest price
- Choose any EC2 instance that start with `c` in this case, I use `c6a.large, c5.large, c4.large, c3.large`
- 4 instance 

### Networking
- ignore everything
- set security group inbound 5656 0.0.0.0/0 for now

- Set Spot Fleet IAM role if you using spot

## Create Task Definition
- Go to ECS > Task Definition > Create
![image](https://user-images.githubusercontent.com/49940811/197299678-85671f16-801a-4cd2-8bd3-9b17a37682b3.png)

- Admire the icons, especially the Fargate icon
- Choose EC2
- Set name
- Set `Task role`
- Set `Task execution role`
- Set `Task Memory` to 1024 MiB
- Set `Task CPU` to 512 Unit

### Add container
- Set the name
- Set `Image` to `ghcr.io/o7-fire/node-nsfw-js-api:latest`
- Set `Memory Limits/Soft Limit` to 1024
- Set `Port mappings` 0 to `Hosts Port` and 5656 to `Container Port` 
- Go to `ENVIRONMENT` section and set `CPU units` to 512
- Create Task
- Brb


# Optional 

## Register ELB on Route 53 (Optional)
- Go to hosted zone
- Create record
- Create A record and AAAA record if you have IPv6
- Route traffic to Alias to Application and Classic Load Balancer select your region and the ELB endpoint

![image](https://user-images.githubusercontent.com/49940811/193961598-38c40dcd-4b6b-4721-9732-68a27ad9c10a.png)

## Test your API (VERY OPTIONAL)
![image](https://user-images.githubusercontent.com/49940811/193975074-b698c7a8-16b9-49f9-b9e5-c137e08363f0.png)

and as you can see 30ms... wait a minute the other side of the world latency is 1 second this is just unacceptable

## Multi-Region
- Ok now deploy the template to other region
- Setup global ElastiCache
- bla bla bla
- Setup Route 53 to latency mode
- Now we test it 

![image](https://user-images.githubusercontent.com/49940811/193991832-28bebb34-086a-4010-88a3-1bee7d8ce876.png)

- I forgot ACM is not global
- Issuing ACM....
- Attach it to ELB
- Gooo

![image](https://user-images.githubusercontent.com/49940811/193992576-087af384-fced-4a4e-bb27-f7b3098827cc.png)

- 4ms!!!!!!! that 2500% improvement.

holy sh*t did we just implement Multi-site active/active
![image](https://user-images.githubusercontent.com/49940811/193995901-757bd6cf-325b-432d-a7ef-c83a139ad02c.png)

## Blue/Green Testing be like
![image](https://user-images.githubusercontent.com/49940811/194030201-d58650d9-89a8-42e2-8c99-6d777df70406.png)

