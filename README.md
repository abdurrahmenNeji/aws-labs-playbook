<!-- ════════════════════════════════════════════════════════════════════════
     ABDURRAHMEN NEJI · AWS LABS PLAYBOOK
     "There is always only one truth." — Securing the cloud, one lab at a time.
     Self-contained Hollow Purple / Void Obsidian SVGs in /assets/ + copy-safe labs.
     ════════════════════════════════════════════════════════════════════════ -->

<p align="center">
  <img src="./assets/hero-banner.svg" width="100%" alt="AWS LABS PLAYBOOK — IAM · Multi-AZ VPC · EC2 · EBS · Multi-AZ RDS · ALB &amp; ASG"/>
</p>

<p align="center">
  <a href="https://github.com/abdurrahmenNeji/aws-labs-playbook"><img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=19&duration=3200&pause=1100&color=C084FC&center=true&vCenter=true&width=860&height=46&lines=Hands-on+AWS+cloud+architecture+%26+security+playbook;IAM+%C2%B7+Multi-AZ+VPC+%C2%B7+EC2+%C2%B7+EBS+%C2%B7+Multi-AZ+RDS+%C2%B7+ALB+%26+ASG;Clean+diagrams%2C+copy-safe+scripts+%26+real-world+gotchas;There+is+always+only+one+truth+%E2%80%94+%E7%9C%9F%E5%AE%9F%E3%81%AF%E3%81%84%E3%81%A4%E3%82%82%E3%81%B2%E3%81%A8%E3%81%A4" alt="AWS Labs Playbook typing banner"/></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/PLAYBOOK-AWS%20CLOUD%20LABS-0d0818?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0iI2YzZThmZiIgZD0iTTE5LjM1IDEwLjA0QTcuNDkgNy40OSAwIDAgMCAxMiA0QzkuMTEgNCA2LjYgNS42NCA1LjM1IDguMDRBNS45OTQgNS45OTQgMCAwIDAgMCAxNGMwIDMuMzEgMi42OSA2IDYgNmgxM2MyLjc2IDAgNS0yLjI0IDUtNSAwLTIuNjQtMi4wNS00Ljc4LTQuNjUtNC45NnoiLz48L3N2Zz4%3D&logoColor=f3e8ff&labelColor=7c3aed" alt="AWS Cloud Labs"/>
  <img src="https://img.shields.io/badge/MODULES-06%20VERIFIED-0d0818?style=for-the-badge&labelColor=7c3aed" alt="06 Verified Modules"/>
  <img src="https://img.shields.io/badge/REGION-us--east--1-0d0818?style=for-the-badge&labelColor=7c3aed" alt="Region us-east-1"/>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/LICENSE-MIT-0d0818?style=for-the-badge&labelColor=7c3aed" alt="MIT License"/></a>
  <a href="https://github.com/abdurrahmenNeji"><img src="https://img.shields.io/badge/AUTHOR-%40abdurrahmenNeji-0d0818?style=for-the-badge&logo=github&logoColor=f3e8ff&labelColor=7c3aed" alt="Author @abdurrahmenNeji"/></a>
</p>

<p align="center"><img src="./assets/energy-divider.svg" width="100%" alt=""/></p>

<p align="center">
  <img src="./assets/terminal-playbook.svg" width="100%" alt="root@aws-void:~# cat playbook.yml — AWS Labs Playbook manifest"/>
</p>

<p align="center"><img src="./assets/energy-divider.svg" width="100%" alt=""/></p>

<h3 align="center">◈ PLAYBOOK MODULES · LAB INDEX ◈</h3>

<p align="center">
  <sub>Click any mission card below to open the full lab runbook, architecture diagram, and troubleshooting notes.</sub>
</p>

<table align="center">
  <tr>
    <td width="50%" align="center">
      <a href="./labs/01-aws-iam.md"><img src="./assets/cards/lab-01.svg" width="400" alt="Lab 01 — AWS Identity and Access Management (IAM)"/></a>
    </td>
    <td width="50%" align="center">
      <a href="./labs/02-vpc-and-ec2-web-server.md"><img src="./assets/cards/lab-02.svg" width="400" alt="Lab 02 — Multi-AZ VPC and EC2 Web Server"/></a>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <a href="./labs/03-amazon-ec2.md"><img src="./assets/cards/lab-03.svg" width="400" alt="Lab 03 — Introduction to Amazon EC2"/></a>
    </td>
    <td width="50%" align="center">
      <a href="./labs/04-amazon-ebs.md"><img src="./assets/cards/lab-04.svg" width="400" alt="Lab 04 — Working with Amazon EBS"/></a>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <a href="./labs/05-amazon-rds.md"><img src="./assets/cards/lab-05.svg" width="400" alt="Lab 05 — Multi-AZ Amazon RDS MySQL and Web App"/></a>
    </td>
    <td width="50%" align="center">
      <a href="./labs/06-alb-auto-scaling.md"><img src="./assets/cards/lab-06.svg" width="400" alt="Lab 06 — Scale and Load Balance Your Architecture"/></a>
    </td>
  </tr>
</table>

<br/>

| # | Module | Core Focus | Key AWS Services | Status |
| :---: | :--- | :--- | :--- | :---: |
| **`01`** | [AWS Identity &amp; Access Management (IAM)](./labs/01-aws-iam.md) | Implicit deny, group-based least privilege, managed vs. inline policies, isolated verification | `IAM` `S3` `EC2` | **Verified** |
| **`02`** | [Multi-AZ VPC &amp; EC2 Web Server](./labs/02-vpc-and-ec2-web-server.md) | `10.0.0.0/16` CIDR layout, public/private route tables, IGW/NAT, SG `:80`, User Data boot | `VPC` `EC2` `IGW` `NAT` | **Verified** |
| **`03`** | [Introduction to Amazon EC2](./labs/03-amazon-ec2.md) | AL2023 Apache boot, CloudWatch/logs, SG `:80`, resize `t2.small` &amp; `10 GiB` EBS, quotas &amp; stop guard | `EC2` `CloudWatch` `EBS` | **Verified** |
| **`04`** | [Working with Amazon EBS](./labs/04-amazon-ebs.md) | Zonal `gp2` volume, SSM shell, `ext3` mount + `/etc/fstab`, S3 snapshot backup &amp; volume restore | `EBS` `SSM` `S3` | **Verified** |
| **`05`** | [Multi-AZ RDS DB &amp; Web App](./labs/05-amazon-rds.md) | Private MySQL Multi-AZ DB, 2-AZ subnet group, SG chaining `:3306`, Address Book app integration | `RDS` `VPC` `EC2` | **Verified** |
| **`06`** | [Scale &amp; Load Balance Architecture](./labs/06-alb-auto-scaling.md) | `WebServerAMI`, public `LabELB` + private ASG (`2–6`), CloudWatch `60%` CPU target tracking | `ALB` `ASG` `AMI` `CloudWatch` | **Verified** |
| `07` | S3 Security &amp; Bucket Policies | Block Public Access, bucket policies, encryption at rest, versioning &amp; static hosting | `S3` `KMS` `IAM` | *Planned* |
| `08` | CloudTrail &amp; Security Auditing | Alarms, log groups, metric filters, API audit trails &amp; security alerting | `CloudTrail` `CloudWatch` | *Planned* |

<p align="center"><img src="./assets/energy-divider.svg" width="100%" alt=""/></p>

<h3 align="center">◈ REFERENCE TOPOLOGY · MULTI-AZ ARCHITECTURE ◈</h3>

<p align="center">
  <a href="./labs/02-vpc-and-ec2-web-server.md"><img src="./assets/diagrams/vpc-multi-az.svg" width="100%" alt="Multi-AZ VPC Reference Architecture (10.0.0.0/16) in us-east-1"/></a>
</p>

<details>
<summary align="center"><sub><b>▶ EXPAND LAB 05 TOPOLOGY · MULTI-AZ RDS MYSQL &amp; SECURITY GROUP CHAINING ◀</b></sub></summary>
<br/>
<p align="center">
  <a href="./labs/05-amazon-rds.md"><img src="./assets/diagrams/rds-multi-az-sg-chain.svg" width="100%" alt="Multi-AZ Amazon RDS MySQL and Security Group Chaining"/></a>
</p>
</details>

<details>
<summary align="center"><sub><b>▶ EXPAND LAB 06 TOPOLOGY · PUBLIC ALB + PRIVATE AUTO SCALING (2–6) ◀</b></sub></summary>
<br/>
<p align="center">
  <a href="./labs/06-alb-auto-scaling.md"><img src="./assets/diagrams/alb-asg-scaling.svg" width="100%" alt="Public Application Load Balancer and Private Auto Scaling Group (2–6)"/></a>
</p>
</details>

<p align="center">
  <sub>
    Runbooks:
    <a href="./labs/01-aws-iam.md"><b>01 IAM ↗</b></a> ·
    <a href="./labs/02-vpc-and-ec2-web-server.md"><b>02 VPC &amp; EC2 ↗</b></a> ·
    <a href="./labs/03-amazon-ec2.md"><b>03 EC2 Lifecycle ↗</b></a> ·
    <a href="./labs/04-amazon-ebs.md"><b>04 EBS Snapshots ↗</b></a> ·
    <a href="./labs/05-amazon-rds.md"><b>05 Multi-AZ RDS ↗</b></a> ·
    <a href="./labs/06-alb-auto-scaling.md"><b>06 ALB &amp; ASG ↗</b></a>
  </sub>
</p>

<p align="center"><img src="./assets/energy-divider.svg" width="100%" alt=""/></p>

<h3 align="center">◈ FIELD-TESTED GOTCHAS · QUICK TRIAGE ◈</h3>

| Symptom | Root Cause | Fast Fix |
| :--- | :--- | :--- |
| **`ERR_CONNECTION_TIMED_OUT`** on live EC2 web server | Browser auto-upgrades `http://` to `https://` (`:443`), or SG has `0` inbound rules | Allow HTTP (`TCP 80`) from `0.0.0.0/0` and explicitly open `http://<public-ip>` |
| **`504 Gateway Timeout`** on `rds-write-config.php` | `DB Security Group` missing inbound MySQL rule (`0 Permission entries`) | Add inbound `MySQL/Aurora` (`TCP 3306`) with **source = `Web Security Group`** |
| **Direct browser timeout on RDS endpoint** | `Public access` is set to **No** (expected private DB hardening) | Reach RDS only from resources inside `Lab VPC` (e.g., `/rds.php` on the EC2 web server) |
| **EC2 Instances table looks empty** | EC2 is **regional** — console is pointing at the wrong AWS Region or filtered | Switch top-right Region to `us-east-1` (N. Virginia) and clear search filters |
| **Wrong instance type** (`t3.micro` vs `t2.micro`) | Newer AWS console defaults to `t3.micro` | **Stop** instance → `Actions → Instance settings → Change instance type` → **Start** *(new Public IP)* |
| **`disableApiStop` error when stopping EC2** | Stop protection is enabled on the instance | Disable stop protection (`Actions → Instance settings → Change stop protection`), then stop |
| **EBS volume won't attach to EC2 instance** | EBS volumes are zonal and must reside in the same AZ as the target instance | Check the EC2 instance AZ (e.g., `us-east-1a`) and create the volume in that exact AZ |
| **RDS Enhanced Monitoring fails (`iam:CreateRole`)** | Lab role restricts IAM role creation during RDS launch | Disable *Enhanced Monitoring* and choose **MySQL** (not Aurora) for the standard form |
| **Wrong subnet selected at launch** | Instance subnet cannot be modified after launch | Terminate and relaunch into `lab-subnet-public2` (enable Auto-assign Public IP) |
| **Stale VPC / Route Table console lists** | Cached console views hide freshly created resources or mix default VPC items | Refresh the table header and enable **Filter by VPC** (`lab-vpc`) in the sidebar |
| **`AccessDenied` / `ec2:StopInstances` error** | Expected behavior for read-only group (`EC2-Support`) | Confirms least-privilege enforcement — test stop/start as `user-3` |
| **User Data script fails to run on boot** | Leading whitespace before `#!/bin/bash` or corrupted pasted URL | Start line 1 at column 0 with `#!/bin/bash` and use raw `wget https://...` |
| **Can't find ASG group metrics checkbox** | UI layout varies by AWS console version | Check Step 4 instead of Step 3, or enable later under the ASG **Monitoring** tab |
| **Can't find the Lab 6 Load Test button** | It lives inside the web app, not the AWS Console | Open the **`LabELB`** DNS name (`*.us-east-1.elb.amazonaws.com`) and click **Load Test** |
| **Both CloudWatch alarms show `OK` under load** | Normal transition while CPU climbs from idle toward `60%` | Wait a minute — `AlarmLow` clears first, then `AlarmHigh` switches to **`In alarm`** |

<p align="center"><img src="./assets/energy-divider.svg" width="100%" alt=""/></p>

<h3 align="center">◈ REPOSITORY STRUCTURE &amp; AWS ARSENAL ◈</h3>

```text
aws-labs-playbook/
├── README.md                              # Playbook portal, index, topology & triage
├── LICENSE                                # MIT License
├── .gitattributes                         # Consistent LF line endings across OSes
├── .gitignore                             # OS, editor & AWS credential hygiene (*.pem, .aws/)
├── assets/
│   ├── hero-banner.svg                    # Animated Hollow Purple hero banner
│   ├── energy-divider.svg                 # Animated dual-pulse section divider
│   ├── terminal-playbook.svg              # Animated YAML manifest terminal
│   ├── footer-wave.svg                    # Animated layered footer wave
│   ├── cards/
│   │   ├── lab-01.svg                     # Lab 01 clickable module card (IAM)
│   │   ├── lab-02.svg                     # Lab 02 clickable module card (VPC & EC2)
│   │   ├── lab-03.svg                     # Lab 03 clickable module card (EC2 Lifecycle)
│   │   ├── lab-04.svg                     # Lab 04 clickable module card (EBS Snapshots)
│   │   ├── lab-05.svg                     # Lab 05 clickable module card (Multi-AZ RDS)
│   │   └── lab-06.svg                     # Lab 06 clickable module card (ALB & ASG)
│   └── diagrams/
│       ├── iam-access-matrix.svg          # Lab 01 IAM least-privilege access flow
│       ├── vpc-multi-az.svg               # Lab 02 Multi-AZ VPC (10.0.0.0/16) diagram
│       ├── ec2-lifecycle-protection.svg   # Lab 03 EC2 launch, resize & guards flow
│       ├── ebs-snapshot-recovery.svg      # Lab 04 EBS attach, S3 snapshot & restore
│       ├── rds-multi-az-sg-chain.svg      # Lab 05 Multi-AZ RDS MySQL & SG chaining
│       └── alb-asg-scaling.svg            # Lab 06 Public ALB + private ASG (2–6)
└── labs/
    ├── 01-aws-iam.md                      # IAM users, groups, policies & checklist
    ├── 02-vpc-and-ec2-web-server.md       # Multi-AZ VPC, routing, SG, EC2 & User Data
    ├── 03-amazon-ec2.md                   # EC2 boot logs, resize, quotas & stop guard
    ├── 04-amazon-ebs.md                   # EBS volume mount via SSM, fstab & snapshots
    ├── 05-amazon-rds.md                   # Multi-AZ RDS MySQL, SG chain & web app
    └── 06-alb-auto-scaling.md             # AMI, LabELB ALB, ASG & CloudWatch alarms
```

<p align="center"><sub><b>AWS SERVICES &amp; FUNDAMENTALS COVERED</b></sub></p>
<p align="center">
  <img src="https://img.shields.io/badge/-IAM-0d0818?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0iI2YzZThmZiIgZD0iTTEyIDFMMyA1djZjMCA1LjU1IDMuODQgMTAuNzQgOSAxMiA1LjE2LTEuMjYgOS02LjQ1IDktMTJWNWwtOS00em0tMSAxNC41bC0zLjUtMy41IDEuNC0xLjQgMi4xIDIuMSA0LjYtNC42IDEuNCAxLjQtNiA2eiIvPjwvc3ZnPg%3D%3D&logoColor=f3e8ff&labelColor=7c3aed" alt="IAM"/>
  <img src="https://img.shields.io/badge/-VPC-0d0818?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0iI2YzZThmZiIgZD0iTTEzIDIyaDh2LTdoLTN2LTRoLTVWOWgzVjJIOHY3aDN2Mkg2djRIM3Y3aDh2LTdIOHYtMmg4djJoLTN6Ii8%2BPC9zdmc%2B&logoColor=f3e8ff&labelColor=7c3aed" alt="VPC"/>
  <img src="https://img.shields.io/badge/-EC2-0d0818?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0iI2YzZThmZiIgZmlsbC1ydWxlPSJldmVub2RkIiBkPSJNMyA0aDE4djZIM1Y0em0zIDJ2MmgyVjZINnptNCAwdjJoOFY2aC04em0tNyA4aDE4djZIM3YtNnptMyAydjJoMnYtMkg2em00IDB2Mmg4di0yaC04eiIvPjwvc3ZnPg%3D%3D&logoColor=f3e8ff&labelColor=7c3aed" alt="EC2"/>
  <img src="https://img.shields.io/badge/-EBS-0d0818?style=for-the-badge&labelColor=7c3aed" alt="EBS"/>
  <img src="https://img.shields.io/badge/-RDS%20MySQL-0d0818?style=for-the-badge&logo=mysql&logoColor=f3e8ff&labelColor=7c3aed" alt="RDS MySQL"/>
  <img src="https://img.shields.io/badge/-SSM%20Session%20Manager-0d0818?style=for-the-badge&labelColor=7c3aed" alt="SSM Session Manager"/>
  <img src="https://img.shields.io/badge/-ALB-0d0818?style=for-the-badge&labelColor=7c3aed" alt="Application Load Balancer"/>
  <img src="https://img.shields.io/badge/-Auto%20Scaling-0d0818?style=for-the-badge&labelColor=7c3aed" alt="Auto Scaling"/>
  <img src="https://img.shields.io/badge/-CloudWatch-0d0818?style=for-the-badge&labelColor=7c3aed" alt="CloudWatch"/>
  <img src="https://img.shields.io/badge/-Security%20Groups-0d0818?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0iI2YzZThmZiIgZD0iTTEyIDJMNCA1djYuMDljMCA1LjA1IDMuNDEgOS43NiA4IDEwLjkxIDQuNTktMS4xNSA4LTUuODYgOC0xMC45MVY1bC04LTN6Ii8%2BPC9zdmc%2B&logoColor=f3e8ff&labelColor=7c3aed" alt="Security Groups"/>
  <img src="https://img.shields.io/badge/-Route%20Tables-0d0818?style=for-the-badge&labelColor=7c3aed" alt="Route Tables"/>
  <img src="https://img.shields.io/badge/-NAT%20Gateway-0d0818?style=for-the-badge&labelColor=7c3aed" alt="NAT Gateway"/>
  <img src="https://img.shields.io/badge/-User%20Data-0d0818?style=for-the-badge&logo=gnubash&logoColor=f3e8ff&labelColor=7c3aed" alt="User Data"/>
  <img src="https://img.shields.io/badge/-Amazon%20Linux%202023-0d0818?style=for-the-badge&logo=linux&logoColor=f3e8ff&labelColor=7c3aed" alt="Amazon Linux 2023"/>
</p>

<p align="center">
  <sub>
    Maintained by <b>Abdurrahmen Neji!</b> ·
    <a href="https://github.com/abdurrahmenNeji">GitHub Profile ↗</a> ·
    <a href="https://www.linkedin.com/in/neji-abdurrahmen/">LinkedIn ↗</a> ·
    <a href="https://github.com/abdurrahmenNeji/abdurrahmen-portfolio">Portfolio ↗</a> ·
    <a href="https://medium.com/@abdurrahmenneji">Medium ↗</a>
  </sub>
</p>

<p align="center">
  <img src="./assets/footer-wave.svg" width="100%" alt="Securing the cloud, one lab at a time — There is always only one truth."/>
</p>
