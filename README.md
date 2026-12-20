<!-- ════════════════════════════════════════════════════════════════════════
     ABDURRAHMEN NEJI · AWS LABS PLAYBOOK
     "There is always only one truth." — Securing the cloud, one lab at a time.
     Self-contained Hollow Purple / Void Obsidian SVGs in /assets/ + copy-safe labs.
     ════════════════════════════════════════════════════════════════════════ -->

<p align="center">
  <img src="./assets/hero-banner.svg" width="100%" alt="AWS LABS PLAYBOOK — IAM Least Privilege · Multi-AZ VPC · Security Groups · EC2"/>
</p>

<p align="center">
  <a href="https://github.com/abdurrahmenNeji/aws-labs-playbook"><img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=19&duration=3200&pause=1100&color=C084FC&center=true&vCenter=true&width=820&height=46&lines=Hands-on+AWS+cloud+architecture+%26+security+playbook;IAM+Least+Privilege+%C2%B7+Multi-AZ+VPC+%C2%B7+EC2+Bootstrapping;Clean+diagrams%2C+copy-safe+scripts+%26+real-world+gotchas;There+is+always+only+one+truth+%E2%80%94+%E7%9C%9F%E5%AE%9F%E3%81%AF%E3%81%84%E3%81%A4%E3%82%82%E3%81%B2%E3%81%A8%E3%81%A4" alt="AWS Labs Playbook typing banner"/></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/PLAYBOOK-AWS%20CLOUD%20LABS-0d0818?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0iI2YzZThmZiIgZD0iTTE5LjM1IDEwLjA0QTcuNDkgNy40OSAwIDAgMCAxMiA0QzkuMTEgNCA2LjYgNS42NCA1LjM1IDguMDRBNS45OTQgNS45OTQgMCAwIDAgMCAxNGMwIDMuMzEgMi42OSA2IDYgNmgxM2MyLjc2IDAgNS0yLjI0IDUtNSAwLTIuNjQtMi4wNS00Ljc4LTQuNjUtNC45NnoiLz48L3N2Zz4%3D&logoColor=f3e8ff&labelColor=7c3aed" alt="AWS Cloud Labs"/>
  <img src="https://img.shields.io/badge/MODULES-02%20VERIFIED-0d0818?style=for-the-badge&labelColor=7c3aed" alt="02 Verified Modules"/>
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
</table>

<br/>

| # | Module | Core Focus | Key AWS Services | Status |
| :---: | :--- | :--- | :--- | :---: |
| **`01`** | [AWS Identity &amp; Access Management (IAM)](./labs/01-aws-iam.md) | Implicit deny, group-based least privilege, managed vs. inline policies, isolated verification | `IAM` `S3` `EC2` | **Verified** |
| **`02`** | [Multi-AZ VPC &amp; EC2 Web Server](./labs/02-vpc-and-ec2-web-server.md) | `10.0.0.0/16` CIDR layout, public/private route tables, IGW/NAT, SG `:80`, User Data boot | `VPC` `EC2` `IGW` `NAT` | **Verified** |
| `03` | S3 Security &amp; Bucket Policies | Block Public Access, bucket policies, encryption at rest, versioning &amp; static hosting | `S3` `KMS` `IAM` | *Planned* |
| `04` | RDS Private Tier &amp; Bastion / SSM | Multi-AZ database isolation, subnet groups, SG chaining, private tier hardening | `RDS` `VPC` `SSM` | *Planned* |
| `05` | CloudWatch Monitoring &amp; CloudTrail | Alarms, log groups, metric filters, API audit trails &amp; security alerting | `CloudWatch` `CloudTrail` | *Planned* |

<p align="center"><img src="./assets/energy-divider.svg" width="100%" alt=""/></p>

<h3 align="center">◈ REFERENCE TOPOLOGY · MULTI-AZ VPC ◈</h3>

<p align="center">
  <a href="./labs/02-vpc-and-ec2-web-server.md"><img src="./assets/diagrams/vpc-multi-az.svg" width="100%" alt="Multi-AZ VPC Reference Architecture (10.0.0.0/16) in us-east-1"/></a>
  <br/><sub>Interactive runbook &amp; CIDR breakdown in <a href="./labs/02-vpc-and-ec2-web-server.md"><b>labs/02-vpc-and-ec2-web-server.md ↗</b></a> · IAM access matrix in <a href="./labs/01-aws-iam.md"><b>labs/01-aws-iam.md ↗</b></a></sub>
</p>

<p align="center"><img src="./assets/energy-divider.svg" width="100%" alt=""/></p>

<h3 align="center">◈ FIELD-TESTED GOTCHAS · QUICK TRIAGE ◈</h3>

| Symptom | Root Cause | Fast Fix |
| :--- | :--- | :--- |
| **`ERR_CONNECTION_TIMED_OUT`** on live EC2 web server | Browser auto-upgrades `http://` to `https://` (`:443`), but Security Group only permits HTTP (`:80`) | Explicitly open `http://<public-ip>` in an Incognito window |
| **EC2 Instances table looks empty** | EC2 is **regional** — console is pointing at the wrong AWS Region or filtered | Switch top-right Region to `us-east-1` (N. Virginia) and clear search filters |
| **Wrong instance type** (e.g., `t3.micro` vs `t2.micro`) | AWS launch wizard often defaults to a newer family | **Stop** instance → `Actions → Instance settings → Change instance type` → **Start** *(new Public IP assigned)* |
| **Wrong subnet selected at launch** | Instance subnet cannot be modified after launch | Terminate and relaunch into `lab-subnet-public2` (enable Auto-assign Public IP) |
| **Stale VPC / Route Table console lists** | Cached console views hide freshly created resources or mix default VPC items | Refresh the table header and enable **Filter by VPC** (`lab-vpc`) in the sidebar |
| **`AccessDenied` / `ec2:StopInstances` error** | Expected behavior for read-only group (`EC2-Support`) | Confirms least-privilege enforcement is working — test stop/start as `user-3` |
| **User Data script fails to run on boot** | Leading whitespace before `#!/bin/bash` or corrupted pasted URL | Start line 1 at column 0 with `#!/bin/bash` and use raw `wget https://...` |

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
│   │   ├── lab-01.svg                     # Lab 01 clickable module card
│   │   └── lab-02.svg                     # Lab 02 clickable module card
│   └── diagrams/
│       ├── iam-access-matrix.svg          # Lab 01 IAM least-privilege access flow
│       └── vpc-multi-az.svg               # Lab 02 Multi-AZ VPC (10.0.0.0/16) diagram
└── labs/
    ├── 01-aws-iam.md                      # IAM users, groups, policies & checklist
    └── 02-vpc-and-ec2-web-server.md       # Multi-AZ VPC, routing, SG, EC2 & User Data
```

<p align="center"><sub><b>AWS SERVICES &amp; FUNDAMENTALS COVERED</b></sub></p>
<p align="center">
  <img src="https://img.shields.io/badge/-IAM-0d0818?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0iI2YzZThmZiIgZD0iTTEyIDFMMyA1djZjMCA1LjU1IDMuODQgMTAuNzQgOSAxMiA1LjE2LTEuMjYgOS02LjQ1IDktMTJWNWwtOS00em0tMSAxNC41bC0zLjUtMy41IDEuNC0xLjQgMi4xIDIuMSA0LjYtNC42IDEuNCAxLjQtNiA2eiIvPjwvc3ZnPg%3D%3D&logoColor=f3e8ff&labelColor=7c3aed" alt="IAM"/>
  <img src="https://img.shields.io/badge/-VPC-0d0818?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0iI2YzZThmZiIgZD0iTTEzIDIyaDh2LTdoLTN2LTRoLTVWOWgzVjJIOHY3aDN2Mkg2djRIM3Y3aDh2LTdIOHYtMmg4djJoLTN6Ii8%2BPC9zdmc%2B&logoColor=f3e8ff&labelColor=7c3aed" alt="VPC"/>
  <img src="https://img.shields.io/badge/-EC2-0d0818?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0iI2YzZThmZiIgZmlsbC1ydWxlPSJldmVub2RkIiBkPSJNMyA0aDE4djZIM1Y0em0zIDJ2MmgyVjZINnptNCAwdjJoOFY2aC04em0tNyA4aDE4djZIM3YtNnptMyAydjJoMnYtMkg2em00IDB2Mmg4di0yaC04eiIvPjwvc3ZnPg%3D%3D&logoColor=f3e8ff&labelColor=7c3aed" alt="EC2"/>
  <img src="https://img.shields.io/badge/-Security%20Groups-0d0818?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0iI2YzZThmZiIgZD0iTTEyIDJMNCA1djYuMDljMCA1LjA1IDMuNDEgOS43NiA4IDEwLjkxIDQuNTktMS4xNSA4LTUuODYgOC0xMC45MVY1bC04LTN6Ii8%2BPC9zdmc%2B&logoColor=f3e8ff&labelColor=7c3aed" alt="Security Groups"/>
  <img src="https://img.shields.io/badge/-Route%20Tables-0d0818?style=for-the-badge&labelColor=7c3aed" alt="Route Tables"/>
  <img src="https://img.shields.io/badge/-NAT%20Gateway-0d0818?style=for-the-badge&labelColor=7c3aed" alt="NAT Gateway"/>
  <img src="https://img.shields.io/badge/-User%20Data-0d0818?style=for-the-badge&logo=gnubash&logoColor=f3e8ff&labelColor=7c3aed" alt="User Data"/>
  <img src="https://img.shields.io/badge/-Amazon%20Linux%202023-0d0818?style=for-the-badge&logo=linux&logoColor=f3e8ff&labelColor=7c3aed" alt="Amazon Linux 2023"/>
</p>

<p align="center">
  <sub>
    Maintained by <b>Abdurrahmen Neji</b> ·
    <a href="https://github.com/abdurrahmenNeji">GitHub Profile ↗</a> ·
    <a href="https://www.linkedin.com/in/neji-abdurrahmen/">LinkedIn ↗</a> ·
    <a href="https://github.com/abdurrahmenNeji/abdurrahmen-portfolio">Portfolio ↗</a> ·
    <a href="https://medium.com/@abdurrahmenneji">Medium ↗</a>
  </sub>
</p>

<p align="center">
  <img src="./assets/footer-wave.svg" width="100%" alt="Securing the cloud, one lab at a time — There is always only one truth."/>
</p>
