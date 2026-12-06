
<img width="1920" height="882" alt="image" src="https://github.com/user-attachments/assets/92871736-7e31-4808-ae08-d80aa24cc153" />

# 🌐 AWS VPC Setup – Step-by-Step Guide

This guide documents how I created a custom **Virtual Private Cloud (VPC)** in AWS (`us-east-1`) with **Public and Private Subnets**, custom **Route Tables**, an **Internet Gateway (IGW)**, and a **NAT Gateway** for secure outbound internet access.



---

## 📌 Step 1: Create VPC
1. Go to **AWS Console → VPC**
2. Click **Create VPC**
3. Select **VPC only**
4. Enter:
   - **Name:** `mycode11`
   - **IPv4 CIDR:** `10.0.0.0/16`
   - **Tenancy:** Default
5. Click **Create VPC**

---

## 📌 Step 2: Create Subnets
We will create two subnets across different Availability Zones:
- Public Subnet
- Private Subnet

### 🌍 Public Subnet
1. Go to **Subnets → Create subnet**
2. Select your VPC (`mycode11`)
3. Enter:
   - **Name:** `my-public-subnet`
   - **Availability Zone:** `us-east-1a`
   - **IPv4 CIDR:** `10.0.0.0/24`
4. Click **Create subnet**

### 🔒 Private Subnet
1. Go to **Subnets → Create subnet**
2. Select your VPC (`mycode11`)
3. Enter:
   - **Name:** `my-private-subnet`
   - **Availability Zone:** `us-east-1c` (different AZ from public subnet)
   - **IPv4 CIDR:** `10.0.1.0/24`
4. Click **Create subnet**

---

## 📌 Step 3: Create Internet Gateway (IGW)
1. Go to **Internet gateways**
2. Click **Create internet gateway**
3. Enter **Name:** `my-IGW-mycode11`
4. Click **Create internet gateway**

---

## 📌 Step 4: Attach IGW to VPC
1. Select `my-IGW-mycode11`
2. Click **Actions → Attach to VPC**
3. Select your VPC (`mycode11`)
4. Click **Attach internet gateway**

---

## 📌 Step 5: Create Public Route Table
1. Go to **Route tables → Create route table**
2. Enter:
   - **Name:** `my-public-RT`
   - **VPC:** `mycode11`
3. Click **Create route table**

---

## 📌 Step 6: Add Internet Route for Public Access
1. Select `my-public-RT`
2. Go to **Routes → Edit routes**
3. Add route:
   - **Destination:** `0.0.0.0/0`
   - **Target:** Internet Gateway (`my-IGW-mycode11`)
4. Click **Save changes**

---

## 📌 Step 7: Associate Public Subnet
1. Under `my-public-RT`, go to **Subnet associations**
2. Click **Edit subnet associations**
3. Select `my-public-subnet`
4. Click **Save associations**

---

## 📌 Step 8: Create Private Route Table
1. Go to **Route tables → Create route table**
2. Enter:
   - **Name:** `my-private-RT`
   - **VPC:** `mycode11`
3. Click **Create route table**

---

## 📌 Step 9: Create NAT Gateway (For Private Subnet Internet Access)
A NAT Gateway allows instances in the private subnet to access the internet securely (for OS updates and packages) without exposing them to inbound public traffic.

1. Go to **NAT gateways → Create NAT gateway**
2. Configure:
   - **Subnet:** Select `my-public-subnet`
   - **Connectivity type:** Public
   - **Elastic IP allocation ID:** Click **Allocate Elastic IP**
3. Click **Create NAT gateway**

### 💡 Important Note on Elastic IP
- An Elastic IP acts as a static public IPv4 address
- Unlike normal EC2 public IPs, it does not change on restart
- Required for a public NAT Gateway to communicate with the internet

---

## 📌 Step 10: Add Route for Private Subnet
1. Select `my-private-RT`
2. Go to **Routes → Edit routes**
3. Add route:
   - **Destination:** `0.0.0.0/0`
   - **Target:** NAT Gateway
4. Click **Save changes**

---

## 📌 Step 11: Associate Private Subnet
1. Under `my-private-RT`, go to **Subnet associations**
2. Click **Edit subnet associations**
3. Select `my-private-subnet`
4. Click **Save associations**

---

## 📌 Step 12: Network ACL & Security Groups
- AWS automatically creates a default **Network ACL (NACL)** for the VPC (stateless, subnet-level firewall)
- **Security Groups** control inbound and outbound traffic at the EC2 instance level (stateful)

---

## 📌 Step 13: Clean Up Resources (Avoid AWS Billing)
After testing, always clean up paid resources in this exact order:
1. **Terminate** test EC2 instances (stopping still keeps EBS volumes)
2. **Delete** the NAT Gateway and wait for status `Deleted`
3. **Release** all unused Elastic IP addresses
4. **Delete** the custom VPC (`mycode11`)

---

## ✅ Architecture Summary
- **Region:** `us-east-1` (N. Virginia)
- **VPC CIDR:** `10.0.0.0/16` (`mycode11`)
- **Public Subnet (`us-east-1a`):** Internet access via **Internet Gateway** (`my-IGW-mycode11`)
- **Private Subnet (`us-east-1c`):** Outbound-only internet access via **NAT Gateway** (not directly reachable from outside 🔒)

## 🚀 Real-World Placement Tip
- **Public Subnet:** Load Balancer (ALB) / Bastion Host / NAT Gateway
- **Private Subnet:** Application Servers / Databases (RDS)

---

**Author:** Rahul Yadavrao Likhar | [GitHub](https://www.google.com/search?q=https://github.com/rahullikhar) | [LinkedIn](https://www.linkedin.com/in/rahul-likhaar-r8329495512/)
