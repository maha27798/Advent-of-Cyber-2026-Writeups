# Day 21 — Top of the Stairs
## Linux Privilege Escalation: From Foothold to Root

| | |
|---|---|
| **Platform** | TryHackMe |
| **Event** | Advent of Cyber 2026 — Day 21 |
| **Room** | Top of the Stairs |
| **Type** | Walkthrough — AttackBox + Lab Machine |
| **Estimated Time** | 45 minutes |
| **Date Completed** | 21 December 2026 |
| **Topic** | Linux Privilege Escalation |
| **Vulnerability** | CVE-2025-32463 |



---

## 1. Overview

In Day 21 of Advent of Cyber 2026, I explored Linux privilege escalation and how attackers can move from an ordinary user account to full administrative control.

The scenario involved Techo taking control of the `techo-relay` machine. Although an ordinary user account was available, the important files and administrative controls were protected by root-level permissions.

The objective was to identify a weakness in the installed `sudo` version, understand how the vulnerability worked, and use the lab-provided exploit to obtain root access.

The central concept was:

**Low-privilege foothold → Enumeration → Vulnerability identification → Privilege escalation → Root verification**

## 2. Learning Objectives

By completing this room, I explored how to:

1. Understand privilege escalation and why it matters.
2. Differentiate between vertical and horizontal privilege escalation.
3. Understand the Linux root account and UID 0.
4. Identify SUID permissions.
5. Enumerate a Linux machine before exploitation.
6. Identify a vulnerable `sudo` version.
7. Understand CVE-2025-32463.
8. Verify successful privilege escalation.

---

## 3. Task 1 — The Final Stand Begins

### Understanding the Scenario

The room introduced a new threat: Techo had gone rogue and reclaimed administrative access to the `techo-relay` machine.

A low-privilege account was available, but it did not provide access to administrative files or system-level controls.

This introduced an important distinction:

- **Foothold:** Initial access to a machine through an ordinary user account.
- **Root access:** Full administrative control over the Linux system.

### Connecting Through SSH

The lab provided an SSH username and password for the initial connection.

The general SSH syntax is:

```bash
ssh username@MACHINE_IP
```

For this room, the provided account was `bandit-hunter`.

After establishing the SSH connection, commands entered in the terminal were executed on the remote Linux machine rather than the AttackBox.

**Security learning:** SSH provides remote access, but the permissions available after login depend on the account being used.

---

## 4. Task 2 — From Foothold to Root

### What Is Privilege Escalation?

Privilege escalation is the process of gaining higher permissions than those initially assigned to a user account.

For example, an ordinary Linux user may have permission to access personal files but may not be allowed to modify protected system files.

If an attacker discovers a vulnerability or misconfiguration, they may be able to gain additional privileges.

### Types of Privilege Escalation

| Type | Explanation |
|---|---|
| Vertical privilege escalation | Moving from a lower-privilege account to a higher-privilege account, such as root |
| Horizontal privilege escalation | Accessing another user's account or resources at the same privilege level |

This room focused on **vertical privilege escalation**.

### Understanding the Root Account

In Linux, the root account is the superuser.

Its user ID is:

```text
UID 0
```

Root can access and modify system resources that ordinary users cannot.

Obtaining a root shell means gaining extensive administrative control over the machine.

### Understanding SUID

SUID stands for **Set User ID**.

Normally, a program executes with the permissions of the user who launches it. When the SUID bit is enabled, the program executes with the permissions of its file owner.

Example:

```bash
ls -l /usr/bin/passwd
```

Example permission output:

```text
-rwsr-xr-x 1 root root 68208 Mar 23 2024 /usr/bin/passwd
```

The lowercase `s` in the owner's execute position indicates that SUID is enabled.

The `/usr/bin/passwd` program is owned by root, allowing ordinary users to change their own passwords through a controlled privileged operation.

However, a vulnerability in a SUID-enabled program can become dangerous if it allows unintended privileged operations.

### Important SUID Permission Detail

- Lowercase `s`: SUID is enabled and the owner's execute permission is set.
- Uppercase `S`: SUID is enabled, but the owner's execute permission is not set.

This distinction is useful when reviewing Linux file permissions.

### Understanding PwnKit

The room also introduced **PwnKit (CVE-2021-4034)**.

PwnKit affected `pkexec`, a component of the polkit toolkit. The vulnerability demonstrated how a flaw in a trusted privileged Linux component could allow an ordinary local user to obtain root privileges.

The key lesson was that trusted system utilities can become attack paths when their implementation contains security weaknesses.

### Understanding Baron Samedit

Another example discussed was **Baron Samedit (CVE-2021-3156)**.

This vulnerability affected `sudo`, a commonly used utility for executing commands with elevated permissions.

The room used these historical vulnerabilities to explain why trusted system components must be kept updated and properly configured.

---

## 5. Task 3 — Finding the Weakness

Before attempting privilege escalation, I needed to understand the target machine and identify the installed software version.

This process is called **enumeration**.

Enumeration means gathering information about a system, its users, permissions, configurations, and installed software to identify possible weaknesses.

### Step 1 — Identify the Current User

The first command was:

```bash
id
```

**Observed output:**

```text
uid=1001(bandit-hunter) gid=1001(bandit-hunter) groups=1001(bandit-hunter)
```

This confirmed that the current account was `bandit-hunter`.

Important observations:

- UID was `1001`.
- The account was not root.
- It did not belong to the sudo group.

This confirmed that the initial foothold had limited privileges.

### Step 2 — Check the Installed Sudo Version

Next, I checked the installed version of `sudo`.

```bash
sudo --version
```

**Observed output:**

```text
Sudo version 1.9.15p5
```

The room identified this version as vulnerable to:

**CVE-2025-32463**

The vulnerability affected `sudo` versions 1.9.14 through 1.9.17, according to the supplied room material.

### Step 3 — Review Sudo Permissions

I also checked which commands the current user was permitted to execute through `sudo`.

```bash
sudo -l
```

**Observed output:**

```text
Sorry, user bandit-hunter may not run sudo on techo-relay.
```

This confirmed that the account did not have normal sudo privileges.

However, the vulnerability was in `sudo` itself, meaning the lack of a sudoers permission did not eliminate the security risk.

### Understanding CVE-2025-32463

The vulnerability involved the `--chroot` option, also available through the short option `-R`.

Normally, `--chroot` changes the apparent root directory used by a process.

The security issue was related to the order in which `sudo` performed path resolution and policy checks.

The vulnerable behaviour allowed paths inside a user-controlled chroot environment to be resolved before the sudoers policy was checked.

### How the Vulnerability Worked

The room explained the following sequence:

1. An attacker prepares a fake root directory.
2. A modified `nsswitch.conf` file is placed inside it.
3. The configuration redirects certain lookups to an attacker-controlled shared library.
4. Vulnerable `sudo` resolves paths inside the fake root before completing its policy check.
5. The attacker-controlled library is loaded with elevated privileges.
6. Its code can execute with root privileges.

The important point is that the vulnerability could be abused even when the ordinary account was not permitted to execute normal sudo commands.

### The Vulnerable and Fixed Versions

| Item | Version / Detail |
|---|---|
| Vulnerable version observed in the lab | `1.9.15p5` |
| CVE | `CVE-2025-32463` |
| Abused option | `--chroot` / `-R` |
| Configuration file involved | `nsswitch.conf` |
| Fixed release identified by the room | `1.9.17p1` |

**Security lesson:** Software version enumeration is an important part of penetration testing. A version number can reveal whether a system is affected by a known vulnerability.

---

## 6. Task 4 — The Climb

After confirming the vulnerable version and understanding the vulnerability, the next task was to use the lab-provided exploit.

### Examining the Provided Files

The room provided two files in the user's home directory:

```text
library.c
exploit.sh
```

They had different responsibilities.

| File | Purpose |
|---|---|
| `library.c` | Source code for the shared library used in the lab exploit |
| `exploit.sh` | Script that prepares the environment and triggers the vulnerability |

The files could be inspected with a text editor:

```bash
nano library.c
nano exploit.sh
```

To exit Nano:

```text
CTRL + X
```

### Understanding `library.c`

The C source file contained a function marked as a constructor.

A constructor function executes automatically when a shared library is loaded.

The room explained that the function:

- Used `setreuid(0,0)` to set real and effective user IDs to root.
- Used `setregid(0,0)` to set real and effective group IDs to root.
- Started a Bash shell.

This demonstrated how code loaded with elevated privileges could affect the permissions of the resulting process.

### Understanding `exploit.sh`

The script automated the lab's exploit process.

Its described stages were:

1. Create a temporary working directory.
2. Prepare a fake root filesystem.
3. Copy required group configuration.
4. Place a modified `nsswitch.conf` in the fake root.
5. Compile the supplied C source into a shared library.
6. Trigger the vulnerable `sudo` behaviour through its chroot option.

This was an example of how an attacker can chain multiple system behaviours together to exploit a vulnerability.

### Executing the Lab-Provided Exploit

With the SSH session still connected as the low-privilege user, the room instructed participants to execute the supplied script:

```bash
cd ~
./exploit.sh
```

The expected prompt in the room changed to a root shell:

```text
root@techo-relay:/#
```

The change in prompt indicated that the exploit had succeeded, but it was still necessary to verify the user's identity.

---

## 7. Verifying Root Access

A changed terminal prompt alone should not be treated as sufficient evidence.

I used the `id` command again:

```bash
id
```

**Observed output:**

```text
uid=0(root) gid=0(root) groups=0(root),1001(bandit-hunter)
```

### Comparing Before and After

| Before escalation | After escalation |
|---|---|
| User: `bandit-hunter` | User: `root` |
| UID: `1001` | UID: `0` |
| Ordinary permissions | Root-level privileges |

The most important change was:

```text
uid=0(root)
```

This confirmed that the current shell was running with root privileges.

### Accessing the Protected Lab File

The room then used the root shell to read a protected file:

```bash
cat /root/flag.txt
```

The file contained the final lab flag, which is intentionally not reproduced in this writeup.

This completed the privilege-escalation objective.

---

## 8. Attack Methodology Summary

The room demonstrated a practical privilege-escalation workflow.

```text
Initial SSH Access
       |
       v
Low-Privilege Account
       |
       v
User Enumeration
       |
       v
Check Sudo Version
       |
       v
Identify CVE-2025-32463
       |
       v
Understand the --chroot Weakness
       |
       v
Examine Lab-Provided Exploit Files
       |
       v
Execute Exploit in the Lab
       |
       v
Verify UID 0
       |
       v
Root-Level Access
```

The important lesson was to enumerate first, understand the weakness, and then validate the result.

---

## 9. Defender's Perspective

This room also highlighted several defensive measures.

### 1. Patch Vulnerable Sudo Versions

The room identified `sudo 1.9.17p1` as the fixed release for CVE-2025-32463.

Organisations should maintain an inventory of installed software and apply security updates promptly.

### 2. Follow the Principle of Least Privilege

Users should receive only the permissions required for their responsibilities.

Avoid unnecessary administrative access and review privileged account memberships regularly.

### 3. Audit SUID Executables

SUID-enabled programs should be reviewed to identify unnecessary or risky privileged executables.

Administrators should understand why each SUID permission is required.

### 4. Monitor Privilege Changes

Security teams should investigate:

- Unexpected root shells.
- Unusual privileged process execution.
- Suspicious shared-library loading.
- Unexpected changes to system configuration.
- Unusual use of privileged utilities.

### 5. Review System Configuration

Configuration files and trusted system components should be protected against unauthorised modification.

Regular security assessments can help identify weaknesses before attackers exploit them.

---

## 10. Mistakes and Important Lessons

| Lesson | Why it matters |
|---|---|
| A successful SSH login is not full system control. | Initial access and administrative access are different security levels. |
| Check user identity first. | `id` establishes the current account and group memberships. |
| Enumerate software versions. | Vulnerable versions can reveal known attack paths. |
| Check permissions before assuming access. | `sudo -l` shows the account's normal sudo permissions. |
| Understand the vulnerability before exploiting it. | Blindly executing scripts makes it harder to understand the security impact. |
| Verify root access. | `id` confirms whether the current process has UID 0. |

---

## 11. Key Takeaways

- Privilege escalation allows an attacker to gain permissions beyond their initial access.
- Vertical escalation means moving from an ordinary user to a higher-privilege account.
- Horizontal escalation means accessing another account or resource at the same privilege level.
- Linux root has UID 0.
- SUID allows a program to execute with the permissions of its file owner.
- Trusted system utilities can contain serious security vulnerabilities.
- CVE-2025-32463 demonstrated how vulnerable `sudo` behaviour involving `--chroot` could lead to root access.
- Enumeration is essential before exploitation.
- Successful privilege escalation should be verified using system identity information.
- Patching and least privilege are important defensive controls.

---




---

## Further Learning

TryHackMe rooms recommended in the supplied material:

- [Linux Privilege Escalation](https://tryhackme.com/room/linprivesc)
- [Linux Privilege Escalation: Enumeration](https://tryhackme.com/room/linprivenum)

---

**Written by: Maha Fatima**  
Junior Penetration Tester | Web App & AD Security

- GitHub: https://github.com/maha27798
- LinkedIn: https://www.linkedin.com/in/maha-fatima-cyberdesign/

*Learning by doing. One challenge at a time. 🔐*
