<!-- ════════════════════════════════════════════════════════════════════════
     AWS LABS PLAYBOOK · LAB 01 : AWS IDENTITY AND ACCESS MANAGEMENT (IAM)
     ════════════════════════════════════════════════════════════════════════ -->

<p align="center">
  <a href="../README.md"><img src="https://img.shields.io/badge/-%E2%86%90%20Back%20to%20Playbook-0d0818?style=for-the-badge&labelColor=7c3aed" alt="Back to Playbook"/></a>
  <img src="https://img.shields.io/badge/LAB%2001-IAM-0d0818?style=for-the-badge&labelColor=7c3aed" alt="Lab 01 IAM"/>
  <img src="https://img.shields.io/badge/PRINCIPLE-Least%20Privilege-0d0818?style=for-the-badge&labelColor=3b1d6a" alt="Least Privilege"/>
  <a href="./02-vpc-and-ec2-web-server.md"><img src="https://img.shields.io/badge/-Next%3A%20Lab%2002%20%E2%86%92-0d0818?style=for-the-badge&labelColor=7c3aed" alt="Next: Lab 02"/></a>
</p>

# Lab 01: AWS Identity and Access Management (IAM)

Practical notes on managing IAM users, groups, permission policies, and testing least-privilege access in AWS.

<p align="center"><img src="../assets/energy-divider.svg" width="100%" alt=""/></p>

## Overview

IAM handles **authentication** (who can sign in) and **authorization** (which AWS API actions they can run). Instead of assigning permissions to individual people, AWS best practice is to group permissions by job function and add users to those groups.

<p align="center">
  <img src="../assets/diagrams/iam-access-matrix.svg" width="100%" alt="Lab 01 Architecture — IAM Least-Privilege Access Matrix"/>
</p>

## Core Principles

* **Implicit Deny by Default:** A new IAM user with a console password can log in, but cannot view or modify any AWS resources until permissions are explicitly granted.
* **Group-Based Access:** Attach policies to IAM **User Groups** rather than directly to users. Users inherit permissions automatically when added to a group.
* **Isolated Testing:** Copy the account-specific IAM sign-in URL (`https://<account-id>.signin.aws.amazon.com/console`) from the IAM Dashboard and test restricted users in an Incognito or private window so your admin session stays separate.

## IAM Policy Anatomy

Every IAM policy statement is a JSON rule built around three core fields:

| Field | Purpose | Example |
| :--- | :--- | :--- |
| **Effect** | Allows or blocks the request | `Allow` or `Deny` |
| **Action** | Specific AWS service API calls | `ec2:Describe*`, `ec2:StopInstances`, `s3:ListAllMyBuckets` |
| **Resource** | Target resources covered by the rule | Specific ARN or `*` (all resources) |

## Managed vs. Inline Policies

| Policy Type | Scope & Behavior | Best Used For | Lab Example |
| :--- | :--- | :--- | :--- |
| **Managed Policy** | Standalone policy (AWS-managed or customer-managed) that can be attached to multiple users or groups. Updates apply immediately to every attached identity. | Reusable, role-based access across teams. | `AmazonS3ReadOnlyAccess`, `AmazonEC2ReadOnlyAccess` |
| **Inline Policy** | Embedded 1-to-1 inside a single user, group, or role. Deleted automatically if that identity is deleted. | Strict one-off permissions tied to a single group or user. | Custom `EC2-Admin` policy allowing `Describe`, `Start`, and `Stop` on EC2 |

## Role Mapping Used in This Lab

| IAM User | Assigned Group | Attached Policy | Effective Permissions |
| :--- | :--- | :--- | :--- |
| `user-1` | `S3-Support` | `AmazonS3ReadOnlyAccess` (Managed) | View S3 buckets and objects. Blocked from EC2. |
| `user-2` | `EC2-Support` | `AmazonEC2ReadOnlyAccess` (Managed) | View EC2 instances (including `LabHost`). Blocked from stopping instances or accessing S3. |
| `user-3` | `EC2-Admin` | Custom Inline Policy | View, Start, and Stop EC2 instances. |

## Verification Checklist

1. **Confirm baseline:** Inspect `user-1` before group assignment to verify zero permissions despite having a console password.
2. **Assign groups:** Add each user to their matching group and verify each group shows `1` member.
3. **Test `user-1`:** Open S3 (can view bucket) and EC2 Instances (returns `not authorized`).
4. **Test `user-2`:** Open EC2 Instances (can view `LabHost`), attempt to stop it (fails with `ec2:StopInstances` authorization error).
5. **Test `user-3`:** Open EC2 Instances and stop `LabHost` (state transitions to `Stopping` / `Stopped`).

## Practical Gotchas

* **Empty EC2 Instances List:** EC2 is a regional service. If `LabHost` does not appear when signed in as `user-2` or `user-3`, check the AWS Region dropdown in the top-right corner (for example, `us-east-1` N. Virginia) and clear any table search filters.
* **Read-Only Errors Are Expected:** Seeing `User is not authorized to perform: ec2:StopInstances` under `user-2` confirms least-privilege enforcement is working as intended.
* **Sandbox Permissions:** In restricted lab accounts, harmless "not authorized" banners may appear in the IAM console (such as Compute Optimizer notices) and do not block the core workflow.

<p align="center"><img src="../assets/energy-divider.svg" width="100%" alt=""/></p>

<p align="center">
  <a href="../README.md"><img src="https://img.shields.io/badge/-%E2%86%90%20Back%20to%20Playbook-0d0818?style=for-the-badge&labelColor=7c3aed" alt="Back to Playbook"/></a>
  &nbsp;
  <a href="./02-vpc-and-ec2-web-server.md"><img src="https://img.shields.io/badge/-Next%3A%20Lab%2002%20%C2%B7%20Multi--AZ%20VPC%20%26%20EC2%20%E2%86%92-0d0818?style=for-the-badge&labelColor=7c3aed" alt="Next: Lab 02 Multi-AZ VPC and EC2"/></a>
</p>
