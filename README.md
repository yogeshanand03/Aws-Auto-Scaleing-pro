# AWS Auto Scaling Project

## 📌 Overview
This project demonstrates how to configure **EC2 Auto Scaling** using an Instance Template, Amazon Linux, and Apache web server.  
Auto Scaling ensures that the desired number of instances are always running.

---

## 🔹 Steps

### Step 1: Create Launch Template
1. Go to **EC2 → Launch Templates → Create launch template**.
2. Template details:
   - Name: `Apache-Template`
   - AMI: Amazon Linux 2
   - Instance Type: **t3.micro**
   - Key Pair: (choose existing or create new)
3. Add **User Data** script for Apache installation:
   ```bash
   #!/bin/bash
   yum update -y
   yum install -y httpd
   systemctl start httpd
   systemctl enable httpd
   echo "This instance is managed by Auto Scaling" > /var/www/html/index.html

### Step 2: Create Auto Scaling Group
1. Go to **EC2 → Auto Scaling Groups → Create**.
2. Choose launch template: `Apache-Template`.
3. Configure:
   - VPC: Select default VPC
   - Subnets: Choose at least 2 (for High Availability)
   - Load Balancer: (Optional – skip if not needed)
4. Set capacity:
   - Desired Capacity = **2**
   - Minimum Capacity = **2**
   - Maximum Capacity = **4**
5. Create Auto Scaling Group.
