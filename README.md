# My-VPC
<img width="1920" height="882" alt="image" src="https://github.com/user-attachments/assets/9e1e63c9-e883-43f7-835d-da4886f974ca" />

Here I created My own VPC
# AWS Custom VPC Architecture (Public & Private Subnets)

Hands-on AWS networking project demonstrating a multi-AZ custom VPC with isolated public and private tiers, custom route tables, Internet Gateway, and NAT Gateway testing in `us-east-1` (N. Virginia).

## Architecture Overview
- **Region:** `us-east-1` (N. Virginia)
- **Custom VPC:** `mycode11` (`10.0.0.0/16`)
- **Public Subnet:** `my-public-subnet` (`us-east-1a`) → associated with `my-public-RT` → routes `0.0.0.0/0` to Internet Gateway (`my-IGW-mycode11`)
- **Private Subnet:** `my-private-subnet` (`us-east-1c`) → associated with `my-private-RT` (no direct inbound internet route; tested outbound connectivity via NAT Gateway before teardown)

## What I Built & Verified
1. Provisioned a custom VPC (`10.0.0.0/16`) instead of relying on the AWS default VPC.
2. Segmented public and private workloads across two Availability Zones (`us-east-1a` and `us-east-1c`).
3. Configured dedicated Route Tables (`my-public-RT` and `my-private-RT`) and attached an Internet Gateway (`my-IGW-mycode11`) strictly to the public tier.
4. Launched and verified public and private EC2 instances, tested Security Group isolation, and performed full post-lab teardown (EC2 termination, NAT Gateway deletion, Elastic IP release, and VPC cleanup) to maintain zero idle cloud spend.

## Resource Map
<img width="1920" height="882" alt="image" src="https://github.com/user-attachments/assets/8b0c2518-a813-4b8f-9030-c0d4cde58de0" />
