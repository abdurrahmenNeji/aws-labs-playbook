<!-- ════════════════════════════════════════════════════════════════════════
     AWS LABS PLAYBOOK · LAB 02 : MULTI-AZ VPC & EC2 WEB SERVER
     ════════════════════════════════════════════════════════════════════════ -->

<p align="center">
  <a href="../README.md"><img src="https://img.shields.io/badge/-%E2%86%90%20Back%20to%20Playbook-0d0818?style=for-the-badge&labelColor=7c3aed" alt="Back to Playbook"/></a>
  <a href="./01-aws-iam.md"><img src="https://img.shields.io/badge/-%E2%86%90%20Lab%2001%3A%20IAM-0d0818?style=for-the-badge&labelColor=3b1d6a" alt="Lab 01: IAM"/></a>
  <img src="https://img.shields.io/badge/LAB%2002-VPC%20%26%20EC2-0d0818?style=for-the-badge&labelColor=7c3aed" alt="Lab 02 VPC and EC2"/>
  <a href="./03-amazon-ec2.md"><img src="https://img.shields.io/badge/-Next%3A%20Lab%2003%20%E2%86%92-0d0818?style=for-the-badge&labelColor=7c3aed" alt="Next: Lab 03"/></a>
</p>

# Lab 02: Build a Multi-AZ VPC and Launch an EC2 Web Server

Practical notes on designing a custom Amazon VPC across two Availability Zones, configuring route tables and security groups, and bootstrapping an Apache web server on EC2 using User Data.

<p align="center"><img src="../assets/energy-divider.svg" width="100%" alt=""/></p>

## Architecture (`10.0.0.0/16`)

Spreading public and private subnets across two Availability Zones provides High Availability so workloads can survive a single data center outage.

<p align="center">
  <img src="../assets/diagrams/vpc-multi-az.svg" width="100%" alt="Lab 02 Architecture — Multi-AZ VPC (10.0.0.0/16) in us-east-1"/>
</p>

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

## Subnet & CIDR Allocation

| Subnet Name | AZ | CIDR Block | Default Route (`0.0.0.0/0`) | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| `lab-subnet-public1-us-east-1a` | `us-east-1a` | `10.0.0.0/24` | `lab-igw` (Internet Gateway) | Public tier and NAT Gateway host |
| `lab-subnet-private1-us-east-1a` | `us-east-1a` | `10.0.1.0/24` | `lab-nat-public1-us-east-1a` | Private tier (outbound internet only) |
| `lab-subnet-public2` | `us-east-1b` | `10.0.2.0/24` | `lab-igw` (Internet Gateway) | Public tier hosting `Web Server 1` |
| `lab-subnet-private2` | `us-east-1b` | `10.0.3.0/24` | `lab-nat-public1-us-east-1a` | Private tier failover in second AZ |

## Key Networking Concepts

* **Public vs. Private Subnets:** A subnet's name does not control its access; its **Route Table** does.
  * **Public route table (`lab-rtb-public`):** Sends `0.0.0.0/0` traffic directly to the **Internet Gateway (`igw`)**, allowing two-way internet communication.
  * **Private route table (`lab-rtb-private1-us-east-1a`):** Sends `0.0.0.0/0` traffic to the **NAT Gateway (`nat`)**, letting private instances fetch updates from the internet while blocking unsolicited inbound connections.
* **Zonal vs. Regional NAT Gateway:**
  * **Zonal NAT Gateway:** Deployed inside a single public subnet in one AZ (`In 1 AZ` in the VPC wizard). Matches classic single-AZ lab architectures.
  * **Regional NAT Gateway:** A newer VPC-level managed exit point that handles traffic across Availability Zones automatically without needing separate zonal NAT Gateways.

## Security Group Configuration

Security Groups act as stateful virtual firewalls at the EC2 instance level.

* **Name:** `Web Security Group`
* **VPC:** `lab-vpc`
* **Inbound Rule:**

| Type | Protocol | Port Range | Source | Description |
| :--- | :--- | :--- | :--- | :--- |
| HTTP | TCP | `80` | `0.0.0.0/0` (Anywhere-IPv4) | Permit web requests |

## EC2 Launch & User Data Bootstrapping

| Setting | Value |
| :--- | :--- |
| **Name** | `Web Server 1` |
| **AMI** | Amazon Linux 2023 AMI |
| **Instance Type** | `t2.micro` |
| **Key Pair** | `vockey` |
| **VPC / Subnet** | `lab-vpc` / `lab-subnet-public2` |
| **Auto-assign Public IP** | Enabled |
| **Security Group** | `Web Security Group` |
| **Root Volume** | 8 GiB `gp3` (default) |

### User Data Script
Runs automatically as `root` on first boot to install Apache, PHP, and the sample web app without requiring SSH access:

```bash
#!/bin/bash
# Install Apache Web Server and PHP
dnf install -y httpd wget php mariadb105-server
# Download Lab files
wget https://aws-tc-largeobjects.s3.us-west-2.amazonaws.com/CUR-TF-100-ACCLFO-2/2-lab2-vpc/s3/lab-app.zip
unzip lab-app.zip -d /var/www/html/
# Turn on web server
chkconfig httpd on
service httpd start
```

> [!TIP]
> Paste the script cleanly with **no leading spaces or blank lines** before `#!/bin/bash` so `cloud-init` executes it properly on first boot.

## Troubleshooting & Practical Gotchas

* **Browser `ERR_CONNECTION_TIMED_OUT` on a live instance:** Modern browsers often force `https://` (port 443) automatically. Because `Web Security Group` only opens port 80, explicitly type `http://<public-ip>` in an Incognito tab.
* **Wrong Instance Type (for example `t3.micro` instead of `t2.micro`):** You do not need to terminate the instance to fix this. **Stop** the instance, go to `Actions -> Instance settings -> Change instance type`, select `t2.micro`, and **Start** it again. Note that stopping and starting generates a new Public IPv4 address unless an Elastic IP is attached.
* **Wrong Subnet Selected at Launch:** An EC2 instance's subnet cannot be changed after creation. If it was placed in a private subnet or the wrong public subnet, terminate and relaunch it.
* **Stale VPC Console Tables:** Newly created route tables or subnets can be hidden behind cached console views. Click the refresh icon in the table header and use **Filter by VPC** (`lab-vpc`) in the left sidebar so you do not edit default VPC route tables by mistake.

<p align="center"><img src="../assets/energy-divider.svg" width="100%" alt=""/></p>

<p align="center">
  <a href="./01-aws-iam.md"><img src="https://img.shields.io/badge/-%E2%86%90%20Previous%3A%20Lab%2001%20%C2%B7%20AWS%20IAM-0d0818?style=for-the-badge&labelColor=3b1d6a" alt="Previous: Lab 01 AWS IAM"/></a>
  &nbsp;
  <a href="../README.md"><img src="https://img.shields.io/badge/-Back%20to%20Playbook-0d0818?style=for-the-badge&labelColor=3b1d6a" alt="Back to Playbook"/></a>
  &nbsp;
  <a href="./03-amazon-ec2.md"><img src="https://img.shields.io/badge/-Next%3A%20Lab%2003%20%C2%B7%20Amazon%20EC2%20%E2%86%92-0d0818?style=for-the-badge&labelColor=7c3aed" alt="Next: Lab 03 Amazon EC2"/></a>
</p>
