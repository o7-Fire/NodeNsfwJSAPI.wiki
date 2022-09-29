# How to setup
- Auto Scale 
- Load Balanced
- Multi AZ
- Cross Region DNS based Load Balancing 
- Failover 
- Container
- Edge Compute
- Cluster Cache
- Multi Region Cluster Cache

on NodeNsfwJSAPI  

# Requirement
- Able to endure shock
- Have an AWS account
- Know tech jargon

# Procedure

## Step 1: Create an Amazon ECS cluster

We allocate 512MB, 0.5 vCPU and set health check. The default port is 5656 so we map that port

- Container Definition

```
Container name    : NodeNSFWJS
Image             : ghcr.io/o7-fire/node-nsfw-js-api:latest
Memory Soft Limit : 0.5GB (512)
Port Mappings     : 5656 TCP

# HEALTHCHECK
Command           : CMD-SHELL,curl -f http://localhost:5656 || exit 1
Interval          : 10 (seconds)
Timeout           : 20 (seconds)
Start period      : 300 (seconds)
Retries           : 3

#ENVIRONMENT
CPU units          : 512
```
 
- Task Definition
```
name                : NodeNSFWJS-Task
Network mode        : awsvpc
Task execution role : Create new
Compatibilities     : FARGATE
Task memory         : 4GB (4096)
Task CPU            : 2 vCPU (2048)
```

- Service Definition
```
Load balancer type  : Application Load Balancer
```
## Step 2: Failed