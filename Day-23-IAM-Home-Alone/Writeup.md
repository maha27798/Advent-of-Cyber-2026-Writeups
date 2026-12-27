# Day 23 — IAM Home Alone: AWS Enumeration and Role-Hopping Privilege Escalation

| Detail | Information |
|---|---|
| **Platform** | TryHackMe |
| **Event** | Advent of Cyber 2026 — Day 23 |
| **Room** | IAM Home Alone: AWS Enumeration and Role-Hopping Privilege Escalation |
| **Type** | Walkthrough — AWS Cloud Security |
| **Estimated Time** | 30 minutes |
| **Date Completed** | 2026-12-24 |
| **Environment** | Disposable AWS environment |
| **Region** | `us-east-1` |
| **Tags** | `aws` `iam` `privilege-escalation` `sts-assumerole` `s3` `lambda` `aoc2026` |

> **Disclaimer:** This writeup explains concepts and methodology only. Lab credentials, the recovered password and the final flag are intentionally redacted.

## 1. Overview

Day 23 focused on **AWS IAM Enumeration and Role-Hopping Privilege Escalation**.

In the scenario, Techo had locked McSkidy and Echo out of the AWS account controlling the Wareville Power Plant.

McSkidy still had access to an old temporary IAM account that Techo had apparently overlooked.

The challenge demonstrated how an attacker could start with a low-privilege identity, enumerate its permissions, assume additional IAM roles, access an S3 bucket and eventually invoke an AWS Lambda function.

The complete attack chain involved:

1. IAM enumeration
2. Identifying role-assumption permissions
3. Assuming the first IAM role
4. Accessing an S3 bucket
5. Discovering a second role and an access code
6. Assuming the second IAM role
7. Invoking a Lambda function

### Learning Objectives

- Enumerate IAM users, policies and roles.
- Understand IAM role assumption and trust relationships.
- Use Switch Role in the AWS Console.
- Read objects from an S3 bucket.
- Inspect Lambda permissions.
- Invoke a Lambda function using the console's Test feature.

## 2. Environment Setup

The lab provided a disposable AWS environment.

The environment was launched through:

**Cloud Details → Generate Environment**

After generation, the AWS Console was accessed using the lab-issued credentials.

The AWS region was set to:

`us-east-1`

The provided username, password, access key ID and secret access key are intentionally excluded from this writeup.

## 3. Task 2 — Enumeration

### Logging into AWS

Used the credentials provided by TryHackMe to sign in as an IAM user.

After login, the AWS Console Home page displayed several **Access denied** messages for widgets such as Cost and Usage and AWS Health.

This suggested that the account had limited permissions.

### Understanding IAM Users

An IAM user is an identity within an AWS account.

It can represent a person or service that needs access to AWS resources.

Permissions can be assigned through:

- Policies attached directly to a user.
- Group memberships.
- Other applicable permission mechanisms.

### Inspecting IAM Users

Navigated to:

**IAM → Users**

The user listing included accounts associated with McSkidy, Echo and Techo.

Most of these accounts had no group membership or attached policies.

The temporary account, however, showed one group membership.

This made the temporary account the starting point for further enumeration.

### Inspecting the Temporary User's Permissions

Opened the temporary user's entry and selected the **Permissions** tab.

Expanded the attached policy to inspect its statements.

The relevant permissions included:

- `iam:ListUsers`
- `iam:GetUser`
- A scoped `sts:AssumeRole` permission

The important discovery was that the `sts:AssumeRole` statement named a specific role.

This provided the next direction for the assessment.

### CloudShell Equivalent

```bash
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)

aws iam list-users

aws iam list-groups-for-user --user-name <username>

aws iam get-policy \
  --policy-arn arn:aws:iam::$ACCOUNT_ID:policy/TempUserPolicy

aws iam get-policy-version \
  --policy-arn arn:aws:iam::$ACCOUNT_ID:policy/TempUserPolicy \
  --version-id v1
```

**Observation:** The temporary account did not have broad administrative permissions. Its scoped role-assumption permission was the important finding.

## 4. Task 3 — Finding a Way: The First Role

### Understanding IAM Roles

An IAM role is an identity with its own set of permissions.

Unlike an IAM user, a role does not have its own password-based login.

Instead, an already authenticated and trusted identity can assume the role temporarily.

A role's **trust policy** defines which principals are allowed to assume it.

These principals may include:

- IAM users
- Other IAM roles
- AWS services

### Tracking Down the Role

Navigated to:

**IAM → Roles**

Searched for the role identified in the temporary user's policy.

Opened the role and inspected its permissions.

The attached inline policy contained:

- An IAM enumeration statement
- An `sts:AssumeRole` statement
- Resource ARNs identifying the scope of access

### Checking Trust Relationships

Opened the **Trust relationships** tab.

The trust policy's `Principal` matched the temporary user's ARN.

This confirmed that the temporary user was trusted to assume the role.

The role's permissions provided read access to a specific S3 bucket and additional IAM enumeration capabilities.

### CloudShell Equivalent

```bash
aws iam list-roles \
  --query "Roles[?starts_with(RoleName,'PowerPlant')].RoleName" \
  --output table

aws iam get-role --role-name <found-role-name>
```

**Result:** The first role was a legitimate next step because both the permission policy and trust relationship supported the role assumption.

## 5. Task 4 — Escalation

### Becoming the Audit Role

The AWS Console provides a feature called **Switch Role**.

It is the console equivalent of calling:

`sts:AssumeRole`

When a user switches roles, the active session temporarily uses the permissions of the assumed role.

The user does not need to log out of the AWS Console.

Entered the AWS account ID and the exact audit role name in the Switch Role form.

After switching successfully, the console operated with the first role's permissions.

### CloudShell Equivalent

```bash
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)

CREDS=$(aws sts assume-role \
    --role-arn arn:aws:iam::$ACCOUNT_ID:role/<AuditRoleName> \
    --role-session-name escalation \
    --query 'Credentials.[AccessKeyId,SecretAccessKey,SessionToken]' \
    --output text)

export AWS_ACCESS_KEY_ID=$(echo $CREDS | awk '{print $1}')
export AWS_SECRET_ACCESS_KEY=$(echo $CREDS | awk '{print $2}')
export AWS_SESSION_TOKEN=$(echo $CREDS | awk '{print $3}')
```

These environment variables configure the AWS CLI to use the temporary credentials returned by STS.

### Accessing the S3 Bucket

Amazon S3 is an object storage service.

Files are stored as objects inside buckets. A principal can list or read objects when its permissions allow it.

Navigated to:

**AWS Console → S3**

The bucket listing showed a bucket associated with the Power Plant.

Opened the bucket and found four objects:

- `ops-access.txt`
- `password.txt`
- `powerplant-status.txt`
- `techo-notes.txt`

### Inspecting the Files

The relevant findings were:

**`password.txt`**

Contained an access code required later by the Lambda function.

The recovered value is intentionally redacted.

**`ops-access.txt`**

Contained a note identifying another role:

`Ops role for PowerPlant systems: <role name>. Assume it if you actually need to touch the controls.`

This revealed the second role needed for the next stage.

### CloudShell Equivalent

```bash
aws iam list-role-policies --role-name <AuditRoleName>

aws iam get-role-policy \
  --role-name <AuditRoleName> \
  --policy-name <PolicyName>

aws s3 ls s3://<bucket-name>/
```

To read an individual object:

```bash
aws s3 cp s3://<bucket-name>/password.txt -
```

**Analysis:** The S3 bucket contained both an access code and a pointer to the next role. Access to these objects enabled the privilege-escalation chain to continue.

### Inspecting the Second Role's Permissions

Returned to:

**IAM → Roles**

Opened the second role identified in `ops-access.txt`.

Inspected its attached inline policy.

The relevant permissions included:

- `lambda:ListFunctions`
- `lambda:GetFunction`
- `lambda:GetFunctionConfiguration`
- `lambda:InvokeFunction`

The `lambda:InvokeFunction` permission was particularly important.

It allowed the assumed role to invoke a Lambda function.

### Switching to the Second Role

Used the Switch Role form again.

The first attempt returned:

**Invalid information in one or more fields**

The issue was resolved by rechecking the account ID and exact role name.

This highlighted that role switching requires the correct account ID and role name.

### CloudShell Equivalent

```bash
aws iam list-role-policies --role-name <OpsRoleName>

aws iam get-role-policy \
  --role-name <OpsRoleName> \
  --policy-name <PolicyName>

CREDS=$(aws sts assume-role \
    --role-arn arn:aws:iam::$ACCOUNT_ID:role/<OpsRoleName> \
    --role-session-name hop2 \
    --query 'Credentials.[AccessKeyId,SecretAccessKey,SessionToken]' \
    --output text)

export AWS_ACCESS_KEY_ID=$(echo $CREDS | awk '{print $1}')
export AWS_SECRET_ACCESS_KEY=$(echo $CREDS | awk '{print $2}')
export AWS_SESSION_TOKEN=$(echo $CREDS | awk '{print $3}')
```

**Result:** The second role provided the Lambda permissions required for the final stage.

## 6. Task 5 — Unlocking the Power Plant

### Understanding AWS Lambda

AWS Lambda is a serverless compute service that runs code in response to events or direct invocations.

The AWS Console provides a **Test** feature that allows users to invoke a function with a selected JSON event payload and inspect its response.

### Finding the Control Function

Used the AWS Console search bar to locate Lambda.

Opened the function:

`PowerPlantUnlock`

Selected the **Test** tab and created a new test event.

### First Invocation — Empty Input

The first test used an empty JSON object:

```json
{}
```

The function returned:

```json
{
  "status": "ACCESS DENIED",
  "message": "Invalid or missing access code. PowerPlant systems remain locked.",
  "components": [
    "[ ] Reactor Core - LOCKED",
    "[ ] Cooling System - LOCKED",
    "[ ] Turbine Control - LOCKED",
    "[ ] Main Gate - LOCKED",
    "[ ] Security Doors - LOCKED"
  ]
}
```

**Observation:** The function required an access code.

The first invocation confirmed that an empty payload was insufficient.

### Second Invocation — Recovered Access Code

Edited the test event and supplied the access code recovered from `password.txt`.

The sensitive value is intentionally omitted.

Example payload structure:

```json
{
  "password": "<recovered access code>"
}
```

Invoked the Lambda function again.

### Successful Result

The function returned:

```json
{
  "status": "ACCESS GRANTED",
  "components": [
    "Reactor Core - UNLOCKED",
    "Cooling System - UNLOCKED",
    "Turbine Control - UNLOCKED",
    "Main Gate - UNLOCKED",
    "Security Doors - UNLOCKED"
  ],
  "flag": "<redacted>"
}
```

**Result:** The function accepted the supplied access code and reported that all Power Plant components were unlocked.

The final flag is intentionally redacted.

### CloudShell Equivalent

First invocation:

```bash
aws lambda invoke \
  --function-name PowerPlantUnlock \
  --payload '{}' \
  --cli-binary-format raw-in-base64-out \
  response.json && python3 -m json.tool response.json
```

Second invocation:

```bash
aws lambda invoke \
  --function-name PowerPlantUnlock \
  --payload '{"password":"<recovered access code>"}' \
  --cli-binary-format raw-in-base64-out \
  response.json && python3 -m json.tool response.json
```

## 7. Full Privilege Escalation Chain

The complete attack path was:

1. **Temporary IAM user:** Started with a forgotten account.
2. **Policy enumeration:** Discovered a scoped `sts:AssumeRole` permission.
3. **First role:** Confirmed the trust relationship and assumed the audit role.
4. **S3 access:** Read the Power Plant bucket.
5. **Sensitive information discovery:** Retrieved an access code and the name of the second role.
6. **Second role:** Assumed the Ops role.
7. **Lambda permissions:** Confirmed permission to invoke the control function.
8. **Function testing:** Invoked `PowerPlantUnlock` with an empty payload and received Access Denied.
9. **Successful invocation:** Supplied the recovered access code.
10. **Impact:** The function reported that all Power Plant components were unlocked.

### Attack Chain Diagram

```text
Temporary IAM User
        |
        | sts:AssumeRole
        v
      Audit Role
        |
        | S3 read access
        v
    Power Plant S3
        |
        +---- password.txt
        |
        +---- ops-access.txt
                    |
                    | identifies second role
                    v
                 Ops Role
                    |
                    | lambda:InvokeFunction
                    v
            PowerPlantUnlock
                    |
                    | Empty payload
                    v
              ACCESS DENIED
                    |
                    | Recovered access code
                    v
              ACCESS GRANTED
                    |
                    v
          Power Plant Unlocked
```

## 8. Mistakes and Lessons Learned

| What Happened | What I Learned |
|---|---|
| The first Switch Role attempt for the second role returned an invalid-information error. | The account ID and role name must match exactly. |
| The first Lambda invocation used an empty JSON payload. | This was useful for identifying that the function required a specific input field. |
| The initial IAM account had very limited access. | Limited permissions do not necessarily mean an identity is harmless; its reachable role-assumption paths must also be reviewed. |

## 9. Tools and Commands Used

### IAM Enumeration

```bash
aws sts get-caller-identity --query Account --output text

aws iam list-users

aws iam list-groups-for-user --user-name <username>

aws iam get-policy --policy-arn <policy-arn>

aws iam get-policy-version \
  --policy-arn <policy-arn> \
  --version-id v1

aws iam list-roles

aws iam get-role --role-name <role-name>
```

### Role Assumption

```bash
aws sts assume-role \
  --role-arn <role-arn> \
  --role-session-name <session-name>
```

Temporary credentials returned by STS can be configured through:

```bash
export AWS_ACCESS_KEY_ID=<temporary-access-key>
export AWS_SECRET_ACCESS_KEY=<temporary-secret-key>
export AWS_SESSION_TOKEN=<temporary-session-token>
```

### Role Policy Inspection

```bash
aws iam list-role-policies --role-name <role-name>

aws iam get-role-policy \
  --role-name <role-name> \
  --policy-name <policy-name>
```

### S3 Enumeration

```bash
aws s3 ls s3://<bucket-name>/

aws s3 cp s3://<bucket-name>/<file> -
```

### Lambda Invocation

```bash
aws lambda invoke \
  --function-name <function-name> \
  --payload '<json-payload>' \
  --cli-binary-format raw-in-base64-out \
  response.json
```

| Tool / Service | Purpose |
|---|---|
| AWS IAM Console | Enumerating users, groups, roles and policies |
| AWS STS | Assuming roles and issuing temporary credentials |
| Switch Role | Changing the active AWS Console role |
| Amazon S3 | Listing and reading bucket objects |
| AWS Lambda | Invoking the Power Plant control function |
| AWS CloudShell | Running AWS CLI commands |

## 10. Defender's View

### 1. Remove Forgotten IAM Accounts

Unused or temporary IAM accounts should be disabled or deleted when no longer required.

The entire attack chain began with an old account that had not been removed.

### 2. Review Trust Policies

IAM trust relationships should be reviewed regularly.

A role should only trust the specific users, roles or services that genuinely need to assume it.

### 3. Enforce Least Privilege

Each identity should receive only the permissions required for its intended task.

A chain of excessive permissions can create an escalation path even when no single account appears highly privileged.

### 4. Protect Sensitive S3 Objects

Avoid storing passwords, access codes and role information in plaintext objects.

Use appropriate bucket policies, encryption, access controls and monitoring.

### 5. Enable MFA

Enable MFA for IAM users where applicable and review AWS security recommendations regularly.

### 6. Monitor Role-Assumption Activity

Monitor CloudTrail events involving:

`sts:AssumeRole`

Look for unusual role-hopping patterns, unexpected principals and suspicious sequences of role assumptions.

### 7. Restrict Lambda Invocation

Sensitive Lambda functions should have tightly scoped invocation permissions.

Functions controlling critical systems should also use additional safeguards, such as approval workflows and appropriate authentication controls.

## 11. Key Takeaways

- An IAM user is an identity that can sign in, while an IAM role is assumed by a trusted principal.
- Switch Role in the AWS Console and `sts:AssumeRole` through the CLI use the same underlying role-assumption mechanism.
- Trust policies determine who can assume a role.
- A low-privilege IAM account can still have a dangerous escalation path.
- S3 buckets can expose sensitive information when access permissions are too broad.
- AWS Lambda permissions can create significant impact when sensitive functions are exposed to unnecessary principals.
- Each stage of an escalation chain can reveal the next stage.
- Least privilege, access reviews, secure storage and CloudTrail monitoring are essential AWS security practices.

## 12. Conclusion

Day 23 demonstrated how cloud privilege escalation can happen through a sequence of individually permitted actions.

A forgotten IAM account provided the initial access. IAM enumeration revealed the first role, the first role provided access to an S3 bucket, and the bucket exposed the information needed to assume a second role.

The second role could invoke a Lambda function, which accepted the recovered access code and unlocked the Power Plant systems.

**The main lesson: Cloud security requires reviewing the complete permission chain, not just the permissions assigned to an individual user.**

---

**Written by: Maha Fatima**  
Junior Penetration Tester | Web App & AD Security

- GitHub: https://github.com/maha27798
- LinkedIn: https://www.linkedin.com/in/maha-fatima-cyberdesign/

*Learning by doing. One challenge at a time. 🔐*
