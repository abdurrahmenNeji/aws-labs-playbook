<!-- ════════════════════════════════════════════════════════════════════════
     AWS LABS PLAYBOOK · LAB 04 : WORKING WITH AMAZON EBS
     ════════════════════════════════════════════════════════════════════════ -->

<p align="center">
  <a href="../README.md"><img src="https://img.shields.io/badge/-%E2%86%90%20Back%20to%20Playbook-0d0818?style=for-the-badge&labelColor=7c3aed" alt="Back to Playbook"/></a>
  <a href="./03-amazon-ec2.md"><img src="https://img.shields.io/badge/-%E2%86%90%20Lab%2003%3A%20EC2-0d0818?style=for-the-badge&labelColor=3b1d6a" alt="Lab 03: EC2"/></a>
  <img src="https://img.shields.io/badge/LAB%2004-AMAZON%20EBS-0d0818?style=for-the-badge&labelColor=7c3aed" alt="Lab 04 Amazon EBS"/>
  <a href="./05-amazon-rds.md"><img src="https://img.shields.io/badge/-Next%3A%20Lab%2005%20%E2%86%92-0d0818?style=for-the-badge&labelColor=7c3aed" alt="Next: Lab 05"/></a>
</p>

# Lab 04: Working with Amazon EBS

**Region:** `us-east-1` (N. Virginia)  
**Availability Zone:** `us-east-1a`  
**Instance:** `Lab` (`i-06e6fd08669806ca0`)

<p align="center"><img src="../assets/energy-divider.svg" width="100%" alt=""/></p>

## Objective

Create an Amazon EBS volume, attach it to an EC2 instance, connect via SSM Session Manager, format and mount it with `/etc/fstab` persistence, take a snapshot backup, simulate data loss, and restore the deleted file from the snapshot.

<p align="center">
  <img src="../assets/diagrams/ebs-snapshot-recovery.svg" width="100%" alt="Lab 04 Architecture — EBS Volume, Snapshot Backup and Recovery"/>
</p>

## What I Did

### 1. Created a New EBS Volume

- Checked the `Lab` EC2 instance's Availability Zone (`us-east-1a`).
- Created a **1 GiB `gp2`** volume (`vol-0fa2ac5446cbf8c1c`) tagged `Name: My Volume` in the same AZ (`us-east-1a`).
  - *Why:* EBS volumes are zonal block storage and can only attach to EC2 instances in the exact same AZ.

### 2. Attached the Volume

- Attached `My Volume` to the `Lab` instance as device **`/dev/sdb`**.
- Confirmed volume status changed from `Available` to `In-use`.

### 3. Connected via SSM Session Manager

- Connected directly to `Lab` using **EC2 → Connect → Session Manager** (IAM-based browser shell, no SSH key or open port 22 required).
- Switched to `ec2-user`:

```bash
sudo su -l ec2-user
```

### 4. Formatted, Mounted & Persisted the File System

Checked existing storage (`df -h`), formatted the raw disk as `ext3`, mounted it to `/mnt/data-store`, added it to `/etc/fstab`, and wrote a test file:

```bash
df -h
sudo mkfs -t ext3 /dev/sdb
sudo mkdir /mnt/data-store
sudo mount /dev/sdb /mnt/data-store

# Persist mount across reboots
echo "/dev/sdb   /mnt/data-store ext3 defaults,noatime 1 2" | sudo tee -a /etc/fstab
cat /etc/fstab

# Verify mount (Linux maps /dev/sdb to /dev/xvdb)
df -h

# Write and verify a test file
sudo sh -c "echo some text has been written > /mnt/data-store/file.txt"
cat /mnt/data-store/file.txt
```

### 5. Created a Snapshot & Simulated Accidental Deletion

* Created a snapshot of `My Volume` named **`My Snapshot`** (`snap-0f783f2a0f39fb573`) under **Elastic Block Store → Snapshots**.
* Deleted the test file from the live volume:

```bash
sudo rm /mnt/data-store/file.txt
ls /mnt/data-store/
```

### 6. Restored the Snapshot to a New Volume

* Created a new 1 GiB `gp3` volume in `us-east-1a` from `My Snapshot`, tagged `Name: Restored Volume`.
  * *(Note: The console showed an expected `ec2:DescribeFastSnapshotRestores` SCP denial under Fast Snapshot Restore — ignored since it is restricted by the lab role.)*
* Attached `Restored Volume` to `Lab` as device **`/dev/sdc`**.
* Mounted it and verified `file.txt` was intact:

```bash
sudo mkdir /mnt/data-store2
sudo mount /dev/sdc /mnt/data-store2
ls /mnt/data-store2/
```

## Key Takeaways

* **Raw block devices:** New EBS volumes need a file system (`mkfs`) and a mount point before they can store files.
* **Persistent mounts:** Always add data volumes to `/etc/fstab` so they remount automatically after a reboot.
* **Volumes vs. snapshots:** Volumes are live, single-AZ block storage; snapshots are incremental backups stored in S3 (replicated across AZs) that can be restored into new volumes anytime.

<p align="center"><img src="../assets/energy-divider.svg" width="100%" alt=""/></p>

<p align="center">
  <a href="./03-amazon-ec2.md"><img src="https://img.shields.io/badge/-%E2%86%90%20Previous%3A%20Lab%2003%20%C2%B7%20Amazon%20EC2-0d0818?style=for-the-badge&labelColor=3b1d6a" alt="Previous: Lab 03 Amazon EC2"/></a>
  &nbsp;
  <a href="./05-amazon-rds.md"><img src="https://img.shields.io/badge/-Next%3A%20Lab%2005%20%C2%B7%20Multi--AZ%20RDS%20%E2%86%92-0d0818?style=for-the-badge&labelColor=7c3aed" alt="Next: Lab 05 Multi-AZ RDS"/></a>
</p>
