# Day 01 — Who's Home? | Windows User Account Investigation

**Platform:** TryHackMe  
**Event:** Advent of Cyber 2026  
**Difficulty:** Beginner-friendly  
**Estimated Time:** 30 minutes  
**Status:** Completed (100%)

## 📌 Room Overview

In this room, I helped McSkidy investigate user accounts on the Wareville Workstation to identify an unauthorised user.

The objective was to understand how Windows manages user accounts, identify administrator privileges, review account creation and login events, and disable a suspicious account.

This challenge introduced the basics of Windows account management and security event investigation.

## 🎯 Learning Objectives

- Understand the role of an Operating System (OS).
- Learn how Windows user accounts work.
- Differentiate between Standard and Administrator accounts.
- Understand Windows built-in accounts and groups.
- Use Local Users and Groups to inspect accounts.
- Use Event Viewer to investigate account creation and successful logins.
- Identify and disable an unauthorised account.

## 🧠 Key Concepts Learned

### 1. Operating System (OS)

An Operating System acts as an interface between computer hardware and the user. It manages system resources, applications, files, and user access.

Examples include:
- Windows
- Linux
- macOS

### 2. Windows User Accounts

A user account identifies a person or entity accessing a computer. It includes a username, authentication credentials, personal files, and settings.

Windows provides different account types:

| Account Type | Description |
|---|---|
| Standard User | Can use applications and manage personal files but has limited system privileges. |
| Administrator | Has elevated privileges to install software, change system settings, and manage other accounts. |

### 3. Windows Groups

Windows uses groups to manage permissions and privileges.

Important groups covered:

- **Users:** Standard user accounts with limited permissions.
- **Administrators:** Accounts with administrative privileges and extensive control over the machine.

Windows also includes built-in accounts such as Administrator and Guest. Unexpected activity involving these accounts should be investigated.

### 4. Local Users and Groups

Local Users and Groups is a Windows management tool used to review accounts and their group memberships.

Important account properties:

- **General:** Displays account information and the option to disable an account.
- **Member Of:** Shows the groups to which an account belongs.

Disabling an account prevents it from being used without deleting the account and its associated information.

### 5. Windows Event Viewer

Event Viewer records important activities occurring on a Windows system.

Two important Security Event IDs covered in this room:

| Event ID | Meaning |
|---|---|
| 4720 | A user account was created. |
| 4624 | An account successfully logged in. |

These events can help an analyst investigate account creation and login activity.

## 🔍 Practical Investigation

The practical challenge involved investigating the Wareville Workstation through its desktop tools.

### Step 1 — Review User Accounts

Opened **Local Users and Groups** and inspected the Users folder to identify accounts available on the workstation.

### Step 2 — Identify Administrators

Opened the Groups folder and inspected the Administrators group to understand which accounts had elevated privileges.

### Step 3 — Investigate New Accounts

Opened Event Viewer and filtered the Security log using Event ID `4720`.

This helped identify newly created user accounts and review who created them.

### Step 4 — Investigate Successful Logins

Filtered the Security log using Event ID `4624`.

The investigation focused on successful logins between:

- 30 November 2026, 18:00
- 1 December 2026, 08:00

This time window helped identify accounts active after Wareville was supposed to be empty.

### Step 5 — Verify Account Activity

Reviewed the Notice Board and Mail applications on the workstation to investigate the accounts identified during the previous steps.

The purpose was to distinguish legitimate account activity from suspicious activity by checking whether each account had a valid explanation.

### Step 6 — Disable the Suspicious Account

Returned to Local Users and Groups, opened the suspicious account's properties, selected:

`Account is disabled`

Then clicked **Apply**.

This completed the account investigation and containment task.

## 🔗 Investigation Workflow

```text
Review Local User Accounts
          |
          v
Identify Administrator Group Members
          |
          v
Filter Event ID 4720
(Account Creation)
          |
          v
Filter Event ID 4624
(Successful Logins)
          |
          v
Review Notice Board and Mail
          |
          v
Identify Suspicious Account
          |
          v
Disable the Account
```

## 🛡️ Defensive Security Takeaways

This room highlighted several important account security practices:

- Regularly audit local user accounts.
- Review administrator group membership.
- Investigate unexpected account creation.
- Monitor successful login events.
- Disable unused or suspicious accounts.
- Apply the principle of least privilege.
- Investigate account activity using system logs before taking action.

## 🧰 Tools Used

- Windows Local Users and Groups
- Windows Event Viewer
- Windows Security Logs
- Wareville Workstation (ElfOS lab environment)

## 💡 Key Takeaways

This challenge helped me understand that user account security is an important part of Windows system administration and cybersecurity.

I learned how to inspect user accounts, identify administrative privileges, filter Windows Security events, investigate suspicious logins, and disable an unauthorised account.

**One important lesson:** An account's existence does not automatically make it legitimate. Its privileges, creation history, and login activity should also be reviewed.


```

## 👩‍💻 Author

**Maha Fatima**  
Junior Penetration Tester | Web App & AD Security

- GitHub: https://github.com/maha27798
- LinkedIn: https://www.linkedin.com/in/maha-fatima-cyberdesign/

*Learning by doing. One challenge at a time. 🔐*

---

**Note:** Room flags and direct answers are intentionally excluded. This writeup documents the methodology, concepts, and practical learning.
