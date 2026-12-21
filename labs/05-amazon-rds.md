<!-- ════════════════════════════════════════════════════════════════════════
     AWS LABS PLAYBOOK · LAB 05 : MULTI-AZ AMAZON RDS & WEB APP
     ════════════════════════════════════════════════════════════════════════ -->

<p align="center">
  <a href="../README.md"><img src="https://img.shields.io/badge/-%E2%86%90%20Back%20to%20Playbook-0d0818?style=for-the-badge&labelColor=7c3aed" alt="Back to Playbook"/></a>
  <a href="./04-amazon-ebs.md"><img src="https://img.shields.io/badge/-%E2%86%90%20Lab%2004%3A%20EBS-0d0818?style=for-the-badge&labelColor=3b1d6a" alt="Lab 04: EBS"/></a>
  <img src="https://img.shields.io/badge/LAB%2005-AMAZON%20RDS-0d0818?style=for-the-badge&labelColor=7c3aed" alt="Lab 05 Amazon RDS"/>
  <a href="./06-alb-auto-scaling.md"><img src="https://img.shields.io/badge/-Next%3A%20Lab%2006%20%E2%86%92-0d0818?style=for-the-badge&labelColor=7c3aed" alt="Next: Lab 06"/></a>
</p>

# Lab 05: Build Your DB Server and Interact With Your DB Using an App

**Region:** `us-east-1` (N. Virginia)  
**VPC:** `Lab VPC` (`vpc-081435d914738d3db`)  
**RDS Instance:** `lab-db` (`lab-db.cndj8enc22sm.us-east-1.rds.amazonaws.com`)  
**Web Server:** `3.90.222.169` (`i-0de96e2043f686cbe`)

<p align="center"><img src="../assets/energy-divider.svg" width="100%" alt=""/></p>

## Objective

Deploy a Multi-AZ Amazon RDS MySQL database inside a private VPC subnet group, restrict inbound database traffic to the web server's security group, and connect a pre-built Address Book web app to read and write data.

<p align="center">
  <img src="../assets/diagrams/rds-multi-az-sg-chain.svg" width="100%" alt="Lab 05 Architecture — Multi-AZ Amazon RDS MySQL and Security Group Chaining"/>
</p>

## What I Did

### 1. Created the Database Security Group

- Created `DB Security Group` (`sg-07d14a91705bd1c48`) inside `Lab VPC`.
- Configured an inbound rule allowing:
  - **Type:** MySQL/Aurora (TCP `3306`)
  - **Source:** `Web Security Group` (referenced by security group ID instead of `0.0.0.0/0`)

### 2. Created the DB Subnet Group

- Created `DB-Subnet-Group` inside `Lab VPC` spanning two Availability Zones:
  - **Availability Zones:** `us-east-1a`, `us-east-1b`
  - **Subnets:** `10.0.1.0/24`, `10.0.3.0/24`

### 3. Launched the Amazon RDS MySQL Database

- **Engine:** MySQL (`MySQL Community`)
- **Template:** `Dev/Test`
- **Deployment:** `Multi-AZ DB instance` (primary + synchronous standby across AZs)
- **Settings:**
  - DB instance identifier: `lab-db`
  - Credentials: Self managed (`main` / `lab-password`)
  - Instance class: `db.t3.micro`
  - Storage: `20 GiB` General Purpose SSD (`gp3`)
- **Connectivity:**
  - VPC: `Lab VPC`
  - DB subnet group: `DB-Subnet-Group`
  - Public access: **No**
  - Security group: `DB Security Group` (removed `default`)
- **Monitoring / Additional config:**
  - Disabled *Enhanced Monitoring* (avoids `iam:CreateRole` permission errors in lab accounts)
  - Initial database name: `lab`
  - Disabled automated backups and encryption for faster lab deployment

### 4. Connected the Web App to RDS

- Opened the web server app at `http://3.90.222.169/rds.php` (clicked **RDS** in the top navigation bar).
- Submitted the connection form:
  - **Endpoint:** `lab-db.cndj8enc22sm.us-east-1.rds.amazonaws.com`
  - **Database:** `lab`
  - **Username:** `main`
  - **Password:** `lab-password`
- Confirmed the **Address Book** loaded with live records from RDS and tested adding, editing, and removing contacts.

## Issues Hit & Fixes

- **Aurora vs. MySQL form:** Initially selected *Aurora (MySQL Compatible)*, which added cluster/ACU/serverless fields. Switched to **MySQL** for the standard RDS form.
- **Direct browser timeout on RDS endpoint:** Opening `lab-db.cndj8enc22sm.us-east-1.rds.amazonaws.com` directly timed out because **Public access** is set to **No** — only resources inside `Lab VPC` can reach it.
- **`504 Gateway Timeout` on `rds-write-config.php`:** `DB Security Group` had `0 Permission entries` under Inbound rules, blocking TCP `3306`. Adding the inbound rule (`MySQL/Aurora`, TCP `3306`, source `Web Security Group`) fixed it immediately.

## Key Takeaways

- **Private by default:** Keep RDS instances off the public internet (`Public access: No`) and only allow traffic from app-tier security groups.
- **Security group chaining:** Referencing `Web Security Group` as the source avoids hardcoding IPs and keeps least-privilege access clean.
- **Multi-AZ prerequisites:** RDS requires a DB subnet group spanning at least two AZs for high availability and automatic failover.

<p align="center"><img src="../assets/energy-divider.svg" width="100%" alt=""/></p>

<p align="center">
  <a href="./04-amazon-ebs.md"><img src="https://img.shields.io/badge/-%E2%86%90%20Previous%3A%20Lab%2004%20%C2%B7%20Amazon%20EBS-0d0818?style=for-the-badge&labelColor=3b1d6a" alt="Previous: Lab 04 Amazon EBS"/></a>
  &nbsp;
  <a href="../README.md"><img src="https://img.shields.io/badge/-Back%20to%20Playbook-0d0818?style=for-the-badge&labelColor=3b1d6a" alt="Back to Playbook"/></a>
  &nbsp;
  <a href="./06-alb-auto-scaling.md"><img src="https://img.shields.io/badge/-Next%3A%20Lab%2006%20%C2%B7%20ALB%20%26%20ASG%20%E2%86%92-0d0818?style=for-the-badge&labelColor=7c3aed" alt="Next: Lab 06 ALB and ASG"/></a>
</p>
