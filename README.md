# Production-Grade AWS VPC with Bastion Host & NAT Gateway

## 📌 Project Overview

This project demonstrates a **secure, production-style AWS VPC architecture** using public and private subnets, a Bastion (Jump) Server, Internet Gateway, and NAT Gateway. The design follows AWS best practices for **network isolation, controlled access, and secure outbound connectivity**.

The goal of this project is to show how real-world cloud infrastructures restrict direct access to private resources while still allowing administrative access and internet connectivity where required.

---

## 🏗️ Architecture Components

### 1️⃣ Virtual Private Cloud (VPC)

* Custom VPC with a dedicated CIDR block
* DNS resolution and DNS hostnames enabled

### 2️⃣ Subnets

* **Public Subnet**: Hosts internet-facing resources
* **Private Subnet**: Hosts backend/private resources

### 3️⃣ Internet Gateway (IGW)

* Attached to the VPC
* Enables inbound and outbound internet access for public subnet resources

### 4️⃣ NAT Gateway (NGW)

* Deployed in the public subnet with an Elastic IP
* Allows private subnet instances to access the internet **without exposing them publicly**

### 5️⃣ Route Tables

**Public Route Table**

* `0.0.0.0/0 → Internet Gateway`

**Private Route Table**

* `0.0.0.0/0 → NAT Gateway`

Each route table is explicitly associated with its respective subnet to maintain strict traffic control.

---

## 🖥️ EC2 Instances

### 🔹 Jump / Bastion Server (Public Subnet)

* Has a public IP
* Acts as the **only SSH entry point** into the VPC
* Stores private key files securely

### 🔹 Public EC2 (Application Server)

* Deployed in public subnet
* Internet-accessible
* SSH access restricted to Bastion Server only

### 🔹 Private EC2 (Backend / Database Client)

* No public IP
* Accessible **only via Bastion Server**
* Uses NAT Gateway for outbound internet access

---

## 🔐 Security Design

* SSH (port 22) allowed **only from Bastion Server** to other EC2 instances
* No direct internet access to private EC2
* Private keys stored only on the Bastion Server with strict permissions (`chmod 400`)
* Database-ready private subnet design (RDS-ready)

---

## 🔄 Traffic Flow Explanation

### SSH Access Flow

```
User Laptop → Bastion Server → Public/Private EC2
```

### Internet Access Flow

```
Public EC2 → Internet Gateway → Internet
Private EC2 → NAT Gateway → Internet Gateway → Internet
```

---

## ✅ What This Project Demonstrates

* Clear understanding of AWS VPC networking
* Proper use of Internet Gateway vs NAT Gateway
* Secure SSH access using a Bastion Host
* Isolation of private resources
* Production-grade routing and subnet association

---

## 🚀 Future Enhancements

* Add Application Load Balancer (ALB)
* Add Auto Scaling Group
* Integrate Amazon RDS in private subnet
* Implement IAM roles and CloudWatch monitoring

---

## 🏁 Conclusion

This project mirrors **real enterprise AWS network architectures** and highlights strong fundamentals in cloud networking, security, and infrastructure design. It is suitable for showcasing skills in **AWS, DevOps, and Cloud Engineering roles**.
