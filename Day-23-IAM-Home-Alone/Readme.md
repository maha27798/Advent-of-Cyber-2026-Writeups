# Day 23 — IAM Home Alone: AWS Enumeration and Role-Hopping Privilege Escalation

| Detail | Information |
|---|---|
| **Platform** | TryHackMe |
| **Event** | Advent of Cyber 2026 — Day 23 |
| **Room** | IAM Home Alone |
| **Type** | AWS IAM Enumeration / Privilege Escalation |
| **Estimated Time** | 30 minutes |
| **Date Completed** | 2026-12-24 |
| **Environment** | Disposable AWS environment |
| **Region** | `us-east-1` |

## Overview

Day 23 focused on AWS IAM enumeration and role-hopping privilege escalation.

The challenge began with a forgotten, low-privilege IAM account. By examining its permissions and following the role trust relationships, I discovered a path through two IAM roles.

The first role provided access to an S3 bucket containing an access code and information about the second role. The second role had permission to invoke an AWS Lambda function, which ultimately unlocked the Power Plant systems when supplied with the recovered access code.

## Learning Objectives

- Enumerate IAM users, groups, roles and policies.
- Understand IAM role assumption and trust relationships.
- Use AWS Switch Role and `sts:AssumeRole`.
- Identify and access S3 bucket objects.
- Inspect Lambda permissions.
- Invoke a Lambda function using the AWS Console Test feature and AWS CLI.

## Attack Methodology

1. Logged in using the lab-provided temporary IAM account.
2. Enumerated IAM users and inspected the temporary account's permissions.
3. Identified a scoped `sts:AssumeRole` permission.
4. Inspected the first role's trust relationship and permissions.
5. Assumed the first role using Switch Role.
6. Accessed the Power Plant S3 bucket.
7. Retrieved an access code and the name of the second role.
8. Assumed the second role and identified its Lambda permissions.
9. Invoked `PowerPlantUnlock` with an empty JSON payload.
10. Supplied the recovered access code and confirmed successful execution.

## Privilege Escalation Chain

```text
Temporary IAM User
       |
       v
Audit Role
       |
       v
S3 Bucket Enumeration
       |
       +--> Recovered access code
       |
       +--> Second role name
                  |
                  v
                Ops Role
                  |
                  v
          Lambda Invocation
                  |
                  v
          PowerPlantUnlock
                  |
                  v
             ACCESS GRANTED
```

## Key AWS Services

| Service | Purpose |
|---|---|
| **AWS IAM** | Users, groups, roles, policies and trust relationships |
| **AWS STS** | Temporary credentials and role assumption |
| **Amazon S3** | Accessing stored objects |
| **AWS Lambda** | Invoking the Power Plant control function |
| **AWS CloudShell** | CLI-based enumeration and testing |

## Important Commands

```bash
aws sts get-caller-identity

aws iam list-users

aws iam list-roles

aws iam get-role --role-name <role-name>

aws sts assume-role \
  --role-arn <role-arn> \
  --role-session-name escalation

aws s3 ls s3://<bucket-name>/

aws lambda invoke \
  --function-name PowerPlantUnlock \
  --payload '{}' \
  --cli-binary-format raw-in-base64-out \
  response.json
```

## Defender's View

- Remove unused and forgotten IAM accounts.
- Apply least-privilege permissions.
- Review IAM role trust policies.
- Avoid storing passwords and sensitive role information in plaintext S3 objects.
- Enable MFA for IAM users.
- Monitor unusual `sts:AssumeRole` activity and role-hopping chains.
- Restrict Lambda invocation permissions for sensitive functions.

## Key Takeaway

**Cloud privilege escalation can happen through a chain of individually permitted actions.**

A forgotten IAM account, overly permissive role trust relationships, exposed S3 objects and excessive Lambda permissions can combine into a complete privilege-escalation path.

## Disclaimer

This writeup documents concepts and methodology from an authorised TryHackMe lab. Lab credentials, recovered passwords and flags are intentionally omitted.

---

**Maha Fatima**  
Junior Penetration Tester | Web App & AD Security

- GitHub: https://github.com/maha27798
- LinkedIn: https://www.linkedin.com/in/maha-fatima-cyberdesign/

*Learning by doing. One challenge at a time. 🔐*
