<!-- ════════════════════════════════════════════════════════════════════════
     AWS LABS PLAYBOOK · LAB 03 : INTRODUCTION TO AMAZON EC2
     ════════════════════════════════════════════════════════════════════════ -->

<p align="center">
  <a href="../README.md"><img src="https://img.shields.io/badge/-%E2%86%90%20Back%20to%20Playbook-0d0818?style=for-the-badge&labelColor=7c3aed" alt="Back to Playbook"/></a>
  <a href="./02-vpc-and-ec2-web-server.md"><img src="https://img.shields.io/badge/-%E2%86%90%20Lab%2002%3A%20VPC-0d0818?style=for-the-badge&labelColor=3b1d6a" alt="Lab 02: VPC"/></a>
  <img src="https://img.shields.io/badge/LAB%2003-AMAZON%20EC2-0d0818?style=for-the-badge&labelColor=7c3aed" alt="Lab 03 Amazon EC2"/>
  <a href="./04-amazon-ebs.md"><img src="https://img.shields.io/badge/-Next%3A%20Lab%2004%20%E2%86%92-0d0818?style=for-the-badge&labelColor=7c3aed" alt="Next: Lab 04"/></a>
</p>

# Lab 03: Introduction to Amazon EC2

**Region:** `us-east-1` (N. Virginia)  
**VPC / Subnet:** `Lab VPC` / `PublicSubnet1`  
**Instance:** `Web Server` (`i-09ed9647cfb0420d3`)

<p align="center"><img src="../assets/energy-divider.svg" width="100%" alt=""/></p>

## Objective

Launch an Amazon EC2 web server with termination protection, monitor its health and boot logs, configure its security group to allow HTTP traffic, resize both compute and EBS storage, inspect EC2 service quotas, and test stop protection.

<p align="center">
  <img src="../assets/diagrams/ec2-lifecycle-protection.svg" width="100%" alt="Lab 03 Architecture — EC2 Lifecycle, Resize and Protection"/>
</p>

## What I Did

### 1. Launched the EC2 Web Server

- Created an **Amazon Linux 2023** instance named `Web Server` (`Name: Web Server` tag).
- Switched the instance type from the newer console default (`t3.micro`) to **`t2.micro`** to match lab grading requirements.
- Selected key pair `vockey`.
- Configured networking inside `Lab VPC` / `PublicSubnet1` with auto-assigned public IPv4.
- Created `Web Server security group` (`sg-082f11ae37f4ebe50`) with **no inbound rules** initially.
- Kept the default **8 GiB** root EBS volume.
- Enabled **Termination protection** under *Advanced details*.
- Passed a User Data script to install and start Apache (`httpd`) on boot:

```bash
#!/bin/bash
dnf install -y httpd
systemctl enable httpd
systemctl start httpd
echo '<html><h1>Hello From Your Web Server!</h1></html>' > /var/www/html/index.html
```

### 2. Monitored the Instance

* Checked **Status checks** to confirm both *System reachability* and *Instance reachability* passed.
* Reviewed default 5-minute CloudWatch metrics under **Monitoring** (CPU, network, CPU credits).
* Inspected **Get system log** and confirmed `cloud-init` installed and enabled `httpd.service`.
* Checked **Get instance screenshot** to verify the console login prompt.

### 3. Opened HTTP Access (Port 80)

* Tested the initial public IP (`3.83.90.209`) in a browser — timed out because the security group had zero inbound rules.
* Added an inbound rule to `Web Server security group`:
  * **Type:** HTTP (TCP `80`)
  * **Source:** `0.0.0.0/0` (Anywhere-IPv4)
* Refreshed the browser and confirmed `Hello From Your Web Server!` loaded.

### 4. Resized Compute & Storage + Enabled Stop Protection

* Stopped `Web Server` (required before changing instance type).
* Upgraded instance type from `t2.micro` to **`t2.small`**.
* Enabled **Stop protection** (`Actions → Instance settings → Change stop protection`).
* Expanded the root EBS volume (`vol-07667e6632f951a6f`, `gp3`) from `8 GiB` to **`10 GiB`**.
* Started the instance back up. It picked up a new public IPv4 address (`54.144.67.120`) while keeping its private IP (`10.0.1.5`), and continued serving `Hello From Your Web Server!`.

### 5. Explored EC2 Limits & Tested Stop Protection

* Opened **Service Quotas → Amazon EC2** and filtered by `running on-demand` to view regional instance limits in `us-east-1`.
* Attempted to stop `Web Server` while stop protection was enabled. Confirmed AWS blocked it with:

> `Failed to stop the instance i-09ed9647cfb0420d3. The instance 'i-09ed9647cfb0420d3' may not be stopped. Modify its 'disableApiStop' instance attribute and try again.`

* Disabled stop protection and stopped the instance cleanly.

## Key Takeaways

* **Console default vs. lab instructions:** Newer AWS accounts default to `t3.micro`; verify the instance type when following older lab specs.
* **Security groups are stateful firewalls:** Without an explicit inbound rule on TCP `80`, the web server is unreachable even when `httpd` is running.
* **Public vs. private IPs:** Stopping and starting an EC2 instance assigns a new public IPv4 address (unless using an Elastic IP), while keeping the private IP and EBS data intact.
* **Protection flags:** Termination protection prevents accidental deletion; stop protection (`disableApiStop`) prevents accidental shutdown.

<p align="center"><img src="../assets/energy-divider.svg" width="100%" alt=""/></p>

<p align="center">
  <a href="./02-vpc-and-ec2-web-server.md"><img src="https://img.shields.io/badge/-%E2%86%90%20Previous%3A%20Lab%2002%20%C2%B7%20VPC%20%26%20EC2-0d0818?style=for-the-badge&labelColor=3b1d6a" alt="Previous: Lab 02 VPC and EC2"/></a>
  &nbsp;
  <a href="./04-amazon-ebs.md"><img src="https://img.shields.io/badge/-Next%3A%20Lab%2004%20%C2%B7%20Amazon%20EBS%20%E2%86%92-0d0818?style=for-the-badge&labelColor=7c3aed" alt="Next: Lab 04 Amazon EBS"/></a>
</p>
