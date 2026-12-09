# TryHackMe Advent of Cyber 2026 – Day 4
## /home Alone: Linux CLI Basics

| Detail | Information |
|---|---|
| Platform | TryHackMe |
| Event | Advent of Cyber 2026 |
| Day | 4 |
| Room | /home Alone |
| Category | Linux CLI |
| Type | Walkthrough |
| Difficulty | Beginner |
| Estimated Time | 30 minutes |
| Date Completed | 2026-12-09 |

**Tags:** `linux` `cli` `enumeration` `systemctl` `apache` `aoc2026`

> **Disclaimer:** This write-up documents the methodology, commands, observations, and cybersecurity concepts learned during the room. Room-specific answer values are intentionally omitted in accordance with the author's learning and documentation approach.

---

## 1. Overview

The TryHackMe room **/home Alone** introduces the fundamentals of the Linux Command Line Interface (CLI).

The scenario involves investigating an old Linux server named `ECTO1-WEB`. Through command-line exploration, the objective is to understand the system's environment, identify its user, inspect system health, and investigate running services.

The investigation focuses on four fundamental questions:

1. **Where am I?** – Identify the current directory and explore files.
2. **Who am I?** – Determine the current user and hostname.
3. **How healthy is the system?** – Inspect uptime, memory, and disk usage.
4. **What is it running?** – Investigate services and web application files.

### Learning Objectives

- Navigate the Linux filesystem.
- Read files using terminal commands.
- Identify basic Linux system information.
- Monitor memory and disk usage.
- Inspect running services.
- Explore Apache web server directories.

## 2. Lab Environment

The room provides a target Linux machine accessible through the TryHackMe AttackBox or an SSH connection over the TryHackMe VPN.

| Parameter | Value |
|---|---|
| Target hostname | `ECTO1-WEB` |
| Username | `mcskidy` |
| Connection method | AttackBox / SSH |
| Operating system | Ubuntu 24.04.4 LTS |
| Web server | Apache2 |

**SSH connection syntax:**

```bash
ssh mcskidy@<TARGET_IP>
```

Replace `<TARGET_IP>` with the IP address displayed by TryHackMe for the current session.

*Note: Target IP addresses can change between sessions.*

---

## 3. Practical Walkthrough – Task 2: Old Ghosts

### Step 1: System Orientation

The first step in investigating an unfamiliar Linux system is identifying the current location, available files, logged-in user, and hostname.

**Commands:**

```bash
pwd
ls
ls -l
ls -a
whoami
hostname
```

| Command | Description | Security Relevance |
|---|---|---|
| `pwd` | Displays the current working directory. | Establishes filesystem location. |
| `ls` | Lists visible files and directories. | Provides an initial filesystem overview. |
| `ls -l` | Displays detailed file information. | Helps inspect ownership and permissions. |
| `ls -a` | Includes hidden files. | Can reveal configuration files and other useful artifacts. |
| `whoami` | Displays the current username. | Identifies the active user context. |
| `hostname` | Displays the system hostname. | Helps identify the target machine. |

**Observation:**

The home directory contained a notes file. Hidden files could also be examined using `ls -a`.

Important hidden files commonly encountered in Linux include:

- `.bash_history` – May contain previously executed shell commands.
- `.bashrc` – Configures interactive Bash shell behaviour.
- `.profile` – Contains login shell initialization settings.
- `.sudo_as_admin_successful` – An indicator that sudo has previously been used successfully.

**Security Insight:**

Hidden files can contain useful forensic information. Shell history, configuration files, and user permissions can help an investigator understand previous activity and the current security context.

### Step 2: Reading Files

After identifying the files in the home directory, the next step was to inspect the available notes.

**Command:**

```bash
cat notes.txt
```

The `cat` command displays the contents of a text file directly in the terminal.

**Observation:**

The notes contained dated development entries describing:

- Initial project development.
- Problems with branching and regular expressions.
- Changes to the project name.
- Interface improvement plans.
- A reminder to add security guardrails.

**Security Insight:**

Plain-text files, configuration files, and developer notes can provide valuable information about a system's history and functionality.

During security assessments, these files may reveal outdated development practices, undocumented components, or potentially sensitive information.

### Step 3: Checking System Uptime

The next step was checking how long the machine had been running.

**Command:**

```bash
uptime -p
```

| Component | Explanation |
|---|---|
| `uptime` | Displays system running time and activity information. |
| `-p` | Produces a human-readable uptime format. |

**Observation:**

The machine had been running for an extended period without a recent reboot.

**Security Insight:**

Long system uptime can indicate that maintenance and reboot schedules need attention.

Some security updates require a reboot before they become fully effective.

### Step 4: Identifying the Linux Distribution

The operating system distribution and version were checked using:

```bash
lsb_release -a
```

**Observation:**

The target was running Ubuntu 24.04.4 LTS.

**Why it matters:**

Identifying the operating system helps administrators and security analysts understand the available tools, package management system, and applicable security updates.

### Step 5: Checking RAM and Disk Usage

Two important commands were used to inspect system resource utilization.

**Memory usage:**

```bash
free -h
```

**Disk usage:**

```bash
df -h
```

| Command | Purpose |
|---|---|
| `free -h` | Displays RAM and swap usage in readable units. |
| `df -h` | Displays filesystem disk space usage. |

The `-h` flag means human-readable.

**Observations:**

- Available memory was relatively limited.
- Swap space was not configured.
- The root filesystem showed high disk utilization.

**Security Insight:**

Insufficient disk space can affect application availability and prevent logs from being written.

Monitoring disk utilization is important for maintaining system stability and ensuring that security logs remain available.

### Step 6: Inspecting Running Services

Linux services are background processes that provide system and application functionality.

The `systemctl` command is used to interact with systemd and inspect service states.

**Commands:**

```bash
systemctl status
```

To inspect the Apache web server:

```bash
systemctl status apache2
```

| Command | Purpose |
|---|---|
| `systemctl status` | Displays the overall system state. |
| `systemctl status apache2` | Displays Apache service information. |

**Observation:**

The system was reported as degraded, with one failed unit.

Apache2 was active and running.

The service information included:

- Service state.
- Process ID.
- Memory consumption.
- Runtime information.
- Associated processes.

Some services observed during the system investigation included:

| Service | Purpose |
|---|---|
| `apache2` | Apache web server. |
| `ssh` | Remote administration. |
| `cron` | Scheduled task execution. |
| `rsyslog` | System logging. |
| `dbus` | Inter-process communication. |
| `polkit` | Authorization management. |
| `snapd` | Snap package management. |
| `amazon-ssm-agent` | AWS Systems Manager agent. |
| `badr` | Custom service requiring further investigation. |

**Security Insight:**

Unexpected or custom services deserve additional investigation.

Security analysts should identify their purpose, associated processes, configuration files, permissions, and logging behaviour.

**Tip:** If `systemctl status` opens a pager, press `q` to exit.

### Step 7: Exploring the Apache Web Root

Apache commonly serves web content from `/var/www/`.

The directory was explored using:

```bash
cd /var/www
ls
```

Then the project directory was accessed:

```bash
cd ecto1
ls
```

The directory contained three important files:

| File | Purpose |
|---|---|
| `index.html` | Web application front page. |
| `quotes.txt` | Text data used by the script. |
| `call-ecto1.sh` | Bash script with CLI/CGI functionality. |

**Security Insight:**

Web roots are important areas during web application security assessments.

Unexpected scripts, exposed configuration files, and improperly protected data files may increase the attack surface.

### Step 8: Inspecting the Bash Script

The script was identified as:

```bash
call-ecto1.sh
```

Its contents were inspected using:

```bash
cat call-ecto1.sh
```

Alternatively, the `less` command can be used:

```bash
less call-ecto1.sh
```

The script described itself as a dual CLI/CGI script.

Its visible implementation included:

- A `QUOTES_FILE` variable pointing to `quotes.txt`.
- A `urldecode()` function.
- URL-encoded input handling.
- A `random_quote()` function.

**Understanding CGI:**

CGI stands for Common Gateway Interface.

It allows a web server to execute an external program or script to process incoming web requests and generate responses.

**Security Insight:**

Scripts that process URL parameters or user-controlled input require careful security review.

Important areas to examine include:

- Input validation.
- URL decoding.
- Command execution.
- File access permissions.
- Error handling.
- Output encoding.

The presence of URL decoding alone does not establish a vulnerability. The complete execution flow must be reviewed before making security conclusions.

---

## 4. Mistakes and Troubleshooting

During the practical exercise, a command typo occurred.

| Mistake | Correction |
|---|---|
| `lab_release -a` | `lsb_release -a` |

**Lesson learned:**

Linux commands must be entered accurately. When an error occurs, read the terminal output carefully.

An error such as `command not found` can help identify a typo or a missing package.

---

## 5. Linux CLI Command Cheat Sheet

### System Orientation

```bash
pwd
whoami
hostname
ls
ls -la
```

### Reading Files

```bash
cat notes.txt
less call-ecto1.sh
```

### System Health

```bash
uptime -p
free -h
df -h
lsb_release -a
```

### Service Enumeration

```bash
systemctl status
systemctl status apache2
```

### Directory Navigation

```bash
cd /var/www
cd ecto1
ls
```

---

## 6. Defender's Perspective

The investigation highlighted several important defensive practices.

**1. Monitor Disk Utilization**

Implement disk usage monitoring and alerts to prevent filesystems from becoming full and disrupting logging or services.

**2. Audit Custom Services**

Investigate unfamiliar services and verify their purpose, ownership, configuration, permissions, and logging.

**3. Secure CGI Scripts**

Review scripts that handle web requests. Validate input, use safe parsing methods, and avoid unsafe command execution.

**4. Protect Shell History**

Restrict access to shell history files and avoid passing passwords or sensitive information directly through command-line arguments.

**5. Maintain System Updates**

Apply security patches regularly and follow an appropriate reboot schedule.

**6. Maintain Development Security**

Track unresolved security tasks in a proper issue-management system instead of leaving security reminders undocumented.

---

## 7. Key Takeaways

Through this room, I learned:

- How to navigate a Linux filesystem using CLI commands.
- How to identify the current user and hostname.
- How to inspect hidden files.
- How to read text files from the terminal.
- How to check system uptime, RAM, and disk utilization.
- How to inspect systemd services using `systemctl`.
- How to explore Apache web server directories.
- How to identify potential security review areas in CGI scripts.
- Why system monitoring and regular maintenance are important.

These fundamentals are useful for Linux administration, SOC analysis, digital forensics, and penetration testing.

---

## 8. Conclusion

The `/home Alone` room provided practical experience with essential Linux CLI commands and basic system enumeration.

By investigating the target machine, I learned how to identify its environment, inspect system resources, examine running services, and explore web server files.

This exercise strengthened my understanding of Linux fundamentals and demonstrated how basic command-line knowledge supports cybersecurity investigations.

---

## 9. Room Completion

**Room:** /home Alone  
**Platform:** TryHackMe  
**Event:** Advent of Cyber 2026 – Day 4

**Written by:** Maha Fatima  
**Focus:** Cybersecurity | Linux Fundamentals | Ethical Hacking

**TryHackMe Profile:** https://tryhackme.com/p/MahaFatima

---

*End of Write-up*
