<!-- ════════════════════════════════════════════════════════════════════════
     AWS LABS PLAYBOOK · LAB 06 : SCALE AND LOAD BALANCE YOUR ARCHITECTURE
     ════════════════════════════════════════════════════════════════════════ -->

<p align="center">
  <a href="../README.md"><img src="https://img.shields.io/badge/-%E2%86%90%20Back%20to%20Playbook-0d0818?style=for-the-badge&labelColor=7c3aed" alt="Back to Playbook"/></a>
  <a href="./05-amazon-rds.md"><img src="https://img.shields.io/badge/-%E2%86%90%20Lab%2005%3A%20RDS-0d0818?style=for-the-badge&labelColor=3b1d6a" alt="Lab 05: RDS"/></a>
  <img src="https://img.shields.io/badge/LAB%2006-ALB%20%26%20ASG-0d0818?style=for-the-badge&labelColor=7c3aed" alt="Lab 06 ALB and ASG"/>
  <img src="https://img.shields.io/badge/MULTI--AZ-Auto%20Scaling-0d0818?style=for-the-badge&labelColor=3b1d6a" alt="Multi-AZ Auto Scaling"/>
</p>

# Lab 06: Scale and Load Balance Your Architecture

**Region:** `us-east-1` (N. Virginia)  
**VPC:** `Lab VPC` (`vpc-05f6368a4e81991fb`)  
**Load Balancer:** `LabELB` (Application Load Balancer, Internet-facing)  
**Auto Scaling Group:** `Lab Auto Scaling Group`

<p align="center"><img src="../assets/energy-divider.svg" width="100%" alt=""/></p>

## Objective

Create an AMI from an existing web server, configure an Application Load Balancer and target group across two public subnets, deploy an Auto Scaling group across two private subnets using a launch template, trigger automatic scale-out with CloudWatch alarms under CPU load, and terminate the original standalone instance.

<p align="center">
  <img src="../assets/diagrams/alb-asg-scaling.svg" width="100%" alt="Lab 06 Architecture — Public ALB and Private Auto Scaling Group (2–6)"/>
</p>

## What I Did

### 1. Created an AMI for Auto Scaling

- Verified **`Web Server 1`** passed **2/2 status checks**.
- Created an image (`Actions → Image and templates → Create image`):
  - **Image name:** `WebServerAMI`
  - **Image description:** `Lab AMI for Web Server`

### 2. Created the Target Group & Application Load Balancer

- **Target Group:**
  - Target type: **Instances**
  - Name: **`LabGroup`**
  - VPC: **`Lab VPC`**
  - Skipped registering targets manually (Auto Scaling handles this later).
- **Application Load Balancer (`LabELB`):**
  - Type: **Application Load Balancer** (Internet-facing, IPv4)
  - VPC: **`Lab VPC`**
  - Subnets: **`Public Subnet 1`** and **`Public Subnet 2`** (across two Availability Zones)
  - Security group: **`Web Security Group`** (removed `default`)
  - Listener `HTTP:80`: Forward to **`LabGroup`**

### 3. Created the Launch Template & Auto Scaling Group

- **Launch Template (`LabConfig`):**
  - Enabled *Auto Scaling guidance*
  - AMI: **`WebServerAMI`** (*My AMIs*)
  - Instance type: **`t2.micro`**
  - Key pair: **`vockey`**
  - Security group: **`Web Security Group`**
  - Advanced details: Enabled **Detailed CloudWatch monitoring** (1-minute granularity)
- **Auto Scaling Group (`Lab Auto Scaling Group`):**
  - Launch template: **`LabConfig`**
  - VPC & subnets: **`Lab VPC`** → **`Private Subnet 1`** and **`Private Subnet 2`**
  - Load balancing: Attached to existing target group **`LabGroup`**
  - Group metrics: Enabled **CloudWatch group metrics collection**
  - Group size: **Desired `2`**, **Minimum `2`**, **Maximum `6`**
  - Scaling policy (`LabScalingPolicy`): **Target tracking scaling policy** on **Average CPU Utilization**, target value **`60`**
  - Tag: `Name: Lab Instance` (propagated to launched instances)

### 4. Verified Load Balancing

- Confirmed **2** instances named **`Lab Instance`** launched automatically.
- Checked **Target Groups → `LabGroup` → Targets** and waited until both instances reported **`healthy`**.
- Copied the **`LabELB`** DNS name (`*.us-east-1.elb.amazonaws.com`) and opened it in a browser to verify the web app loaded through the load balancer.

### 5. Tested Auto Scaling with CloudWatch Alarms

- Opened **CloudWatch → Alarms** and confirmed two target-tracking alarms were created automatically (`AlarmLow` and `AlarmHigh`).
- Clicked **Load Test** inside the load-balanced web app (auto-refreshing page that drives CPU usage up across the fleet).
- Observed **`AlarmLow`** transition from `In alarm` to **`OK`** as CPU climbed away from idle.
- Waited for **`AlarmHigh`** (CPU > 60%) to trigger **`In alarm`**, launching additional **`Lab Instance`** servers automatically beyond the initial 2.

### 6. Terminated the Original Instance

- Selected **`Web Server 1`** only in **EC2 → Instances**.
- Terminated it (`Instance state → Terminate instance`) since the Auto Scaling group now runs the application from `WebServerAMI`.

## Notes & Troubleshooting

- **Group metrics checkbox location:** Depending on the console UI version, *Enable group metrics collection within CloudWatch* can appear in Step 4 instead of Step 3 (and can also be enabled afterward under the Auto Scaling group's **Monitoring** tab).
- **Where to find Load Test:** The **Load Test** button is inside the web app served by the `LabELB` DNS name, not inside the AWS Console.
- **Expected CloudWatch alarm transition:** While idle, `AlarmLow` starts in alarm and `AlarmHigh` is `OK`. Shortly after starting the Load Test, both briefly show `OK` as CPU climbs above the low threshold toward 60%, before `AlarmHigh` switches to `In alarm`.

## Key Takeaways

- **AMI + Launch Template:** Baking an AMI lets Auto Scaling spin up identical instances automatically without manual setup.
- **Public ALB + Private EC2:** Placing the load balancer in public subnets and EC2 instances in private subnets improves security while keeping the app internet-accessible.
- **Target Tracking Scaling:** CloudWatch alarms paired with a target tracking policy automatically add instances during traffic spikes and remove them when load drops.

<p align="center"><img src="../assets/energy-divider.svg" width="100%" alt=""/></p>

<p align="center">
  <a href="./05-amazon-rds.md"><img src="https://img.shields.io/badge/-%E2%86%90%20Previous%3A%20Lab%2005%20%C2%B7%20Multi--AZ%20RDS-0d0818?style=for-the-badge&labelColor=3b1d6a" alt="Previous: Lab 05 Multi-AZ RDS"/></a>
  &nbsp;
  <a href="../README.md"><img src="https://img.shields.io/badge/-Back%20to%20Playbook%20%E2%86%92-0d0818?style=for-the-badge&labelColor=7c3aed" alt="Back to Playbook"/></a>
</p>
