# AWS Private Subnet Web App Project

## Live Demo
http://aws-prod-example-1762591749.eu-north-1.elb.amazonaws.com/

## Architecture
- Bastion Host EC2 instance in public subnet
- Private EC2 instance running web app in private subnet
- Application Load Balancer routing traffic
- VPC with public and private subnets in eu-north-1 (Stockholm)

## Steps I followed
1. Created VPC with public and private subnets
2. Launched bastion host in public subnet
3. Launched private EC2 instance in private subnet
4. Transferred .pem key using SCP
5. SSHed into private instance through bastion host
6. Deployed HTML app using Python HTTP server on port 8000
7. Configured Application Load Balancer with target group on port 8000

## What I learned
- EC2 instances, key pairs, security groups
- SSH tunneling through bastion host
- Application Load Balancer setup
- Deploying apps in private subnets
- Python HTTP server

## Tools Used
- AWS EC2
- AWS VPC
- AWS Application Load Balancer
- Ubuntu Linux
- MobaXterm
- Python HTTP Server
