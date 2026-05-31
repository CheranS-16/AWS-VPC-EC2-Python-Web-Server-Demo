# AWS VPC & EC2 Python Web Server Demo

![AWS](https://img.shields.io/badge/AWS-VPC-orange)
![EC2](https://img.shields.io/badge/Amazon-EC2-yellow)
![Ubuntu](https://img.shields.io/badge/OS-Ubuntu-E95420)
![Python](https://img.shields.io/badge/Python-HTTP_Server-blue)
![Status](https://img.shields.io/badge/Project-Completed-brightgreen)

## Project Overview

This project demonstrates basic AWS networking concepts by hosting a Python HTTP server on an EC2 instance inside a VPC.

The goal was to understand:

- VPC
- Public Subnet
- Internet Gateway
- Security Groups
- Network ACLs (NACL)
- EC2 Networking
- Public and Private IP Addresses

---

## Architecture

```text
Browser
   ↓
Internet
   ↓
Internet Gateway
   ↓
Public Subnet
   ↓
EC2 Instance
   ↓
Python HTTP Server (Port 8000)
```

---

## What I Did

### 1. Created a VPC
- Created a VPC using AWS VPC Console.

### 2. Launched an EC2 Instance
- Selected the created VPC.
- Chose a Public Subnet.
- Assigned a Public IP.
- Used Ubuntu AMI.

### 3. Connected to EC2
```bash
ssh -i key.pem ubuntu@<public-ip>
```

### 4. Started Python Web Server

```bash
python3 -m http.server 8000
```

Output:

```bash
Serving HTTP on 0.0.0.0 port 8000
```

### 5. Configured Security Group

Initially the webpage was not accessible.

Added an inbound rule:

| Type | Protocol | Port | Source |
|--------|----------|--------|---------|
| Custom TCP | TCP | 8000 | 0.0.0.0/0 |

### 6. Verified NACL

- Checked the Network ACL associated with the subnet.
- Default rules already allowed the required traffic.
- No additional changes were needed.

### 7. Accessed the Web Server

Opened:

```text
http://<EC2-Public-IP>:8000
```

Successfully accessed the Python HTTP server page.

---

## Key Learnings

- Difference between Public IP and Private IP
- How Internet Gateway enables internet access
- Purpose of Security Groups
- Difference between Security Groups and NACLs
- How inbound rules control traffic
- How a public subnet allows internet connectivity
