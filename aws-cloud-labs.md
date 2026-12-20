# AWS Foundations Cheat Sheet: IAM, VPC, Security Groups & EC2

Practical notes and architecture reference covering AWS Identity and Access Management (IAM), Virtual Private Cloud (VPC) networking across multiple Availability Zones, Security Groups, and automated EC2 web server provisioning.

---

## 1. AWS IAM (Identity and Access Management)

IAM controls **authentication** (who can sign in) and **authorization** (what actions they are allowed to run against AWS APIs).

### Core Principles
* **Implicit Deny by Default:** A newly created IAM user with a console password can sign in, but has zero permissions to view or modify any AWS service until permissions are explicitly granted.
* **Least Privilege via Groups:** Attach permission policies to **User Groups** based on job roles rather than attaching policies directly to individual users. Users inherit permissions from their group.
* **IAM Sign-In URL:** Account-specific login link found on the IAM Dashboard (`https://<account-id>.signin.aws.amazon.com/console`). Always test restricted IAM users in a private/Incognito window to keep your admin session isolated.

### IAM Policy Structure
Every IAM policy statement is built around three core elements:

| Element | Purpose | Example |
| :--- | :--- | :--- |
| **Effect** | Allows or blocks the action | `Allow` or `Deny` |
| **Action** | Specific AWS service API calls | `ec2:Describe*`, `ec2:StopInstances`, `s3:ListAllMyBuckets` |
| **Resource** | Target AWS resources the rule applies to | Specific ARN or `*` (all resources) |

### Managed vs. Inline Policies
| Policy Type | Scope | Best Used For | Example |
| :--- | :--- | :--- | :--- |
| **Managed Policy** | Standalone, reusable across many users/groups. Updates apply immediately everywhere it is attached. | Standard job roles and repeatable permission sets. | `AmazonS3ReadOnlyAccess`, `AmazonEC2ReadOnlyAccess` |
| **Inline Policy** | Embedded 1-to-1 inside a single user, group, or role. Deleted if the identity is deleted. | Strict one-off permissions tied to a single identity. | Custom policy allowing only `Describe`, `Start`, and `Stop` on EC2 |

---

## 2. AWS VPC & Multi-AZ Networking

A **VPC** is an isolated virtual network inside an AWS Region. Spreading subnets across multiple Availability Zones (AZs) provides High Availability so workloads survive a single data center outage.

### Reference Architecture (`10.0.0.0/16`)

```text
Internet
   |
[ Internet Gateway (lab-igw) ]
   |
+-------------------------------------------------------------------+
| VPC: lab-vpc (10.0.0.0/16)                                        |
|                                                                   |
|  Availability Zone 1 (us-east-1a)   Availability Zone 2 (us-east-1b)
|  +-----------------------------+    +-----------------------------+
|  | Public Subnet 1             |    | Public Subnet 2             |
|  | 10.0.0.0/24                 |    | 10.0.2.0/24                 |
|  | [ NAT Gateway ]             |    | [ EC2: Web Server 1 ]       |
|  | Route: 0.0.0.0/0 -> igw     |    | Route: 0.0.0.0/0 -> igw     |
|  +-----------------------------+    +-----------------------------+
|                                                                   |
|  +-----------------------------+    +-----------------------------+
|  | Private Subnet 1            |    | Private Subnet 2            |
|  | 10.0.1.0/24                 |    | 10.0.3.0/24                 |
|  | Route: 0.0.0.0/0 -> nat     |    | Route: 0.0.0.0/0 -> nat     |
|  +-----------------------------+    +-----------------------------+
+-------------------------------------------------------------------+
```

### Subnet & CIDR Allocation
| Subnet Name | AZ | CIDR Block | Route Table Target (`0.0.0.0/0`) | Role |
| :--- | :--- | :--- | :--- | :--- |
| `lab-subnet-public1-us-east-1a` | `us-east-1a` | `10.0.0.0/24` | Internet Gateway (`igw`) | Public tier + hosts NAT Gateway |
| `lab-subnet-private1-us-east-1a` | `us-east-1a` | `10.0.1.0/24` | NAT Gateway (`nat`) | Private tier (no direct inbound internet) |
| `lab-subnet-public2` | `us-east-1b` | `10.0.2.0/24` | Internet Gateway (`igw`) | Public tier (hosts Web Server 1) |
| `lab-subnet-private2` | `us-east-1b` | `10.0.3.0/24` | NAT Gateway (`nat`) | Private tier (HA failover) |

### Key Networking Components
* **What makes a subnet Public vs. Private?** Not its name, its **Route Table**.
  * **Public Subnet:** Associated with a route table sending `0.0.0.0/0` directly to an **Internet Gateway (IGW)**.
  * **Private Subnet:** Associated with a route table sending `0.0.0.0/0` to a **NAT Gateway**. Instances can pull updates from the internet, but the internet cannot initiate connections back to them.
* **NAT Gateway Modes (Zonal vs. Regional):**
  * **Zonal NAT Gateway:** Lives inside a specific public subnet in one AZ. Standard for single-AZ setups or strict zonal traffic control.
  * **Regional NAT Gateway:** VPC-wide managed exit point that automatically expands across AZs without needing a public subnet in every zone.

---

## 3. Security Groups & EC2 Web Server Setup

### Security Group (Virtual Firewall)
Security Groups operate at the EC2 instance level and control inbound and outbound traffic.
* **Inbound Rule for HTTP Web Server:**
  * **Type:** `HTTP`
  * **Protocol / Port:** `TCP` / `80`
  * **Source:** `0.0.0.0/0` (Anywhere-IPv4)

### Launching & Bootstrapping EC2
* **AMI:** Amazon Linux 2023 (defines the OS).
* **Instance Type:** `t2.micro` (defines vCPU and RAM).
* **Networking:** Must be placed in a **public subnet** with **Auto-assign public IP** enabled to be reachable from the web.
* **User Data Script:** Runs automatically as `root` on first boot to install packages and start services without needing SSH:

```bash
#!/bin/bash
# Install Apache Web Server, PHP, and MariaDB
dnf install -y httpd wget php mariadb105-server

# Download and extract web app
wget [https://aws-tc-largeobjects.s3.us-west-2.amazonaws.com/CUR-TF-100-ACCLFO-2/2-lab2-vpc/s3/lab-app.zip](https://aws-tc-largeobjects.s3.us-west-2.amazonaws.com/CUR-TF-100-ACCLFO-2/2-lab2-vpc/s3/lab-app.zip)
unzip lab-app.zip -d /var/www/html/

# Enable and start Apache
chkconfig httpd on
service httpd start
```

---

## 4. Practical Troubleshooting & Gotchas

* **`ERR_CONNECTION_TIMED_OUT` on a running web server:** Modern browsers automatically try `https://` (port 443). If your Security Group only allows HTTP (port 80), force `http://<public-ip>` explicitly in the address bar.
* **Missing EC2 Instances:** EC2 is a **regional** service. If your Instances table looks empty, check the Region selector in the top-right corner (for example, `us-east-1` N. Virginia).
* **Changing an EC2 Instance Type:** You can switch instance types (such as `t3.micro` to `t2.micro`) without terminating, but you must **Stop** the instance first (`Actions -> Instance settings -> Change instance type`). Note that stopping and starting assigns a new Public IPv4 address unless an Elastic IP is attached.
* **Changing an EC2 Subnet:** Cannot be modified in place after launch. If an instance is launched into the wrong subnet (like a private subnet instead of a public subnet), terminate and relaunch it.
* **Stale VPC Console Views:** Newly created VPCs and route tables may not appear immediately in cached console lists. Click the refresh icon inside the table header and use **Filter by VPC** in the left sidebar to avoid editing default VPC resources by mistake.