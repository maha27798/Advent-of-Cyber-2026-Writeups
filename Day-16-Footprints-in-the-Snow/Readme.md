# Day 16 — Footprints in the Snow: Tracing an SSH Brute-Force Attack

| | |
|---|---|
| **Platform** | TryHackMe |
| **Event** | Advent of Cyber 2026 — Day 16 |
| **Room** | Footprints in the Snow: Tracing an SSH Brute-Force Attack |
| **Type** | SSH Brute-Force / Linux Log Analysis |
| **Estimated Time** | 60 minutes |
| **Date Completed** | 17 December 2026 |
| **Tags** | `ssh` `brute-force` `hydra` `auth-log` `linux-forensics` `aoc2026` |

> **Disclaimer:** This write-up explains concepts and methodology only. The successful-login line, exact timestamp, and compromised account's UID are intentionally redacted in screenshots, in accordance with TryHackMe rules.

---

## 1. Overview

The GET Bandits discovered a forgotten server on Wareville's network and attempted to gain access through SSH.

McSkidy's SOC detected hundreds of failed login attempts before the system was compromised.

This room focused on understanding SSH authentication, automated password guessing with **Hydra**, and investigating Linux authentication logs to identify brute-force activity.

### Learning Objectives

1. Understand SSH and remote authentication.
2. Learn how SSH brute-force attacks work.
3. Identify brute-force activity in Linux authentication logs.
4. Understand defensive techniques for securing SSH servers.

**Lab setup:** AttackBox and a compromised lab machine accessible over SSH.

---

## 2. Task 2 — How SSH Works

**SSH (Secure Shell)** is a network protocol that allows users to securely connect to and manage remote computers.

Administrators commonly use SSH to:

- Manage remote servers.
- Install and update software.
- Transfer files.
- Troubleshoot systems.
- Execute commands remotely.

### SSH Authentication Sequence

| Step | Description |
|---|---|
| 1. Connection | User connects to the SSH service. |
| 2. Username | User specifies the account to access. |
| 3. Password | User provides a password, if password authentication is enabled. |
| 4. Verification | SSH server validates the supplied credentials. |
| 5. Access | Successful authentication creates a remote shell session. |

### Basic SSH Connection

```bash
ssh username@server_ip
```

### Password vs SSH Key Authentication

| Method | Strength | Weakness |
|---|---|---|
| **Password authentication** | Simple to configure and use. | Vulnerable to repeated password guessing if not protected. |
| **SSH key authentication** | Uses cryptographic keys instead of guessable passwords. | Requires secure private-key management. |

Example using an SSH private key:

```bash
ssh -i id_rsa.pem username@server_ip
```

**Why SSH is a target:** A successful SSH login can provide an attacker with a remote shell and access to the permissions of the compromised account.

### Connecting to the Lab Machine

```bash
ssh analyst@<MACHINE_IP>
```

![SSH connection to the lab machine and execution of the id command](day16-ssh-connect-id.png)

**Observation:** The first connection attempt returned:

```text
Permission denied, please try again.
```

The second attempt succeeded with the supplied password and opened an Ubuntu 24.04.1 LTS shell.

The `id` command was used to inspect the current account's UID, GID, and group memberships.

> The exact UID/GID output is intentionally hidden because it corresponds to a listed room answer.

---

## 3. Task 3 — Understanding SSH Brute-Force Attacks

### What Is a Brute-Force Attack?

A **brute-force attack** is an attempt to discover valid credentials by repeatedly trying different password combinations.

Instead of exploiting a software vulnerability, the attacker attempts to guess a user's password.

Weak passwords are especially vulnerable to automated guessing.

### What Does an Attacker Need?

1. **Target server:** IP address or hostname running SSH.
2. **Username:** The account being targeted.
3. **Password list:** A collection of possible passwords to test.

### Manual Guessing vs Automation

Manually entering passwords through SSH is slow and inefficient.

Automated tools can submit many authentication attempts much faster.

### Hydra

**Hydra** is a network login-cracking tool that supports multiple services, including SSH, FTP, and HTTP.

Example command used in the room:

```bash
hydra -l username -P passwords.txt ssh://server_ip
```

| Option | Meaning |
|---|---|
| `-l` | Username to test. |
| `-P` | File containing password candidates. |
| `ssh://` | Specifies SSH as the target service. |
| `server_ip` | Target machine's IP address. |

Example output from the room:

```text
[22][ssh] host: <LAB_IP> login: it-backup password: <REDACTED>
1 of 1 target successfully completed, 1 valid password found
```

> The successful credential is redacted.

### Why Can Brute-Force Attacks Succeed?

- **Weak passwords:** Common passwords can be guessed quickly.
- **Password reuse:** Credentials leaked from another service may work on SSH.
- **Known usernames:** Valid usernames reduce the attacker's guessing effort.
- **Automation:** Tools can perform repeated attempts much faster than a human.

---

## 4. Task 4 — Reading Linux Authentication Logs

Linux authentication events can be recorded in:

```text
/var/log/auth.log
```

This log provides evidence of authentication activity and can help defenders investigate suspicious access attempts.

### Important Authentication Log Entries

| Log Entry | Meaning |
|---|---|
| `Failed password` | Authentication attempt using an incorrect password. |
| `invalid user` | Attempt targeting a username that does not exist. |
| `Accepted password` | Successful password authentication. |

### Recognising Brute-Force Activity

One failed login may simply be a typing mistake.

Repeated failures in a short period are more suspicious.

Common indicators include:

- Many failed attempts from the same source IP.
- Repeated attempts against one username.
- Attempts against multiple usernames.
- A successful login following a large number of failures.

### Filtering Authentication Logs

Find failed password attempts:

```bash
grep "Failed password" /var/log/auth.log
```

Find successful password logins:

```bash
grep "Accepted password" /var/log/auth.log
```

The `grep` command searches a file for matching text, making large authentication logs easier to investigate.

**Important note:** These specific filters focus on password-based authentication events. SSH key authentication produces different log entries, so defenders must also understand the relevant key-authentication events.

---

## 5. Investigating the Compromised Server

Opened the authentication log on the compromised host and searched for relevant entries.

### Commands Used

```bash
cat /var/log/auth.log

grep "Failed password" /var/log/auth.log

grep "Accepted password" /var/log/auth.log
```

![Authentication log showing repeated failed attempts and filtered grep results](day16-authlog.png)

> The successful-login line and its exact timestamp are intentionally hidden.

### What the Logs Revealed

| Observation | Finding |
|---|---|
| **Single source IP** | Failed and successful attempts came from the same source IP. |
| **Multiple usernames** | An invalid username was attempted before the attacker targeted a valid account. |
| **High attempt volume** | Numerous authentication failures appeared within a short period. |
| **Eventual success** | An `Accepted password` entry confirmed that valid credentials were eventually used. |
| **PAM summary** | Messages such as `2 more authentication failures` grouped additional failed attempts within an SSH session. |

### Reconstructing the Attack

1. The attacker initially attempted to authenticate using a username that did not exist.
2. The server recorded these attempts as `invalid user`.
3. The attacker switched to a valid username.
4. Multiple `Failed password` entries appeared for that account.
5. Eventually, an `Accepted password` entry confirmed successful authentication.

This sequence is consistent with an automated SSH brute-force attack.

---

## 6. Attack Chain

```text
Attacker identifies an exposed SSH service
                  |
                  v
Attempts a username that does not exist
                  |
                  v
Server records "invalid user"
                  |
                  v
Attacker switches to a valid username
                  |
                  v
Automated password guessing begins
                  |
                  v
Repeated "Failed password" entries
                  |
                  v
One password matches
                  |
                  v
"Accepted password" appears
                  |
                  v
Successful SSH shell access
```

---

## 7. Mistakes and Lessons Learned

| What Happened | What I Learned |
|---|---|
| My first SSH connection attempt was rejected before the second attempt succeeded. | A single failed login can be normal human error. Repeated failures and their frequency provide stronger evidence of brute-force activity. |
| Reading the unfiltered authentication log was overwhelming. | Using `grep` with specific authentication keywords makes investigation faster and easier. |

---

## 8. Tools and Commands Used

| Tool / Command | Purpose |
|---|---|
| `ssh` | Connect to the remote Linux machine. |
| `id` | Inspect the current user's UID, GID, and group memberships. |
| `hydra` | Demonstrate automated authentication testing in the authorised lab. |
| `cat` | Read authentication log contents. |
| `grep` | Filter failed and successful authentication events. |
| `/var/log/auth.log` | Linux authentication log used during investigation. |

### Command Reference

```bash
# Connect to the lab machine
ssh analyst@<MACHINE_IP>

# Inspect the current account
id

# Read the authentication log
cat /var/log/auth.log

# Find failed password attempts
grep "Failed password" /var/log/auth.log

# Find successful password logins
grep "Accepted password" /var/log/auth.log

# Hydra example — authorised lab only
hydra -l <username> -P <wordlist> ssh://<target_ip>
```

---

## 9. Defender's Perspective

The following measures can help protect SSH servers against brute-force attacks:

1. **Prefer SSH key authentication:** Disable password authentication where practical.
2. **Limit repeated failures:** Use tools such as Fail2Ban to temporarily block sources generating repeated failed logins.
3. **Monitor authentication logs:** Look for repeated failures, multiple usernames, and successful logins after bursts of failures.
4. **Remove forgotten accounts:** Disable unused accounts and remove unnecessary access.
5. **Enforce strong, unique passwords:** Avoid predictable passwords and password reuse.
6. **Restrict SSH exposure:** Use a VPN or bastion host where appropriate, and avoid exposing unnecessary legacy servers.
7. **Alert on suspicious success patterns:** A successful login immediately after repeated failures from the same source deserves investigation.

---

## 10. Key Takeaways

- SSH provides remote access to Linux systems.
- Password authentication can be vulnerable to automated guessing.
- SSH keys provide a stronger authentication mechanism when managed securely.
- Hydra automates password-guessing attempts against supported services.
- `/var/log/auth.log` provides useful evidence of SSH authentication activity.
- `Failed password`, `invalid user`, and `Accepted password` are important log indicators.
- A single failed attempt is not necessarily malicious; volume, timing, and patterns matter.
- `grep` helps analysts extract relevant events from large logs.

**My biggest lesson:** Authentication logs are more than system records. When analysed carefully, they can reconstruct an attacker's behaviour and help confirm whether an attempted intrusion succeeded.

---



## Author

**Maha Fatima**  
Junior Penetration Tester | Web App & AD Security

- **GitHub:** https://github.com/maha27798
- **LinkedIn:** https://www.linkedin.com/in/maha-fatima-cyberdesign/

*Learning by doing. One challenge at a time. 🔐*
