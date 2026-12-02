# AWS High Availability Web Application

A highly available web application built on AWS using Amazon EC2, Application Load Balancer (ALB), VPC, and Apache Web Server.

## Project Overview

This project demonstrates how to deploy a web application on AWS using a secure and highly available architecture.

Two EC2 instances are deployed in private subnets across different Availability Zones. An internet-facing Application Load Balancer distributes incoming HTTP traffic between the instances.

## AWS Services Used

- **Amazon VPC** – Provides an isolated network environment.
- **Public and Private Subnets** – Separates internet-facing and application resources.
- **Amazon EC2** – Hosts the web application.
- **Application Load Balancer (ALB)** – Distributes incoming traffic across EC2 instances.
- **Target Group** – Registers EC2 instances and performs health checks.
- **NAT Gateway** – Provides outbound internet access to private instances.
- **Internet Gateway** – Enables internet connectivity for public subnets.
- **AWS Systems Manager (SSM)** – Allows secure access to EC2 instances without SSH.
- **IAM Role** – Grants EC2 the permissions required for Systems Manager.
- **Apache HTTP Server** – Serves the web pages.

## Architecture

The application follows this traffic flow:

```text
             Internet Users
                   |
                   v
          Internet Gateway
                   |
                   v
       Application Load Balancer
             (Public Subnets)
                   |
                   v
              Target Group
               /       \
              v         v
         EC2 Server 1  EC2 Server 2
          (Private)     (Private)
              |            |
              v            v
          Apache Web    Apache Web
           Server        Server
```

A NAT Gateway provides outbound internet access to private EC2 instances. AWS Systems Manager VPC endpoints support private management access.

## Project Implementation

1. Created a custom VPC.
2. Configured public and private subnets across two Availability Zones.
3. Created and configured security groups.
4. Launched two EC2 instances in private subnets.
5. Attached an IAM role for Systems Manager access.
6. Configured Systems Manager VPC endpoints.
7. Installed and configured Apache on both EC2 instances.
8. Created a Target Group and registered both EC2 instances.
9. Created an internet-facing Application Load Balancer.
10. Configured the ALB listener to forward HTTP traffic to the Target Group.
11. Tested the web application using the ALB DNS name.

## Project Screenshots

Screenshots of the AWS configuration and application testing are available in the `screenshots` folder.

## Project Result

Successfully deployed a web application accessible through an Application Load Balancer DNS name.

The ALB forwards incoming HTTP requests to the registered EC2 instances running Apache Web Server.

## Future Improvements

- Configure Auto Scaling for automatic instance scaling.
- Configure HTTPS using AWS Certificate Manager (ACM).
- Configure a custom domain using Amazon Route 53.
- Automate deployment using CI/CD tools.

## Author

**Sagar Kumar**

GitHub: [heysagar-max](https://github.com/heysagar-max)

