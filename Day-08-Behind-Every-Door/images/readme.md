# 🔎 Behind Every Door: Directory Brute-Forcing with Gobuster

| | |
|---|---|
| **Platform** | TryHackMe |
| **Event** | Advent of Cyber 2026 — Day 8 |
| **Room** | `Behind Every Door: Directory Brute-Forcing with Gobuster` |
| **Category** | Web Enumeration |
| **Type** | Walkthrough (AttackBox + Lab Machine) |
| **Estimated Time** | 25 minutes |
| **Date Completed** | December 12, 2026 |
| **Environment** | Interactive Lab |
| **Tags** | `enumeration` `gobuster` `directory-bruteforce` `exposed-files` `web` `aoc2026` |

> **Disclaimer:** This writeup covers concepts and methodology only. The exact hidden path, password, and flag are intentionally omitted or redacted in screenshots, in line with TryHackMe's rules.

---

## 1. Overview

Day 8 of TryHackMe Advent of Cyber 2026 focused on **directory brute-forcing and web enumeration using Gobuster**.

McSkidy suspects that the GET Bandits may target The Wareville Gazette next. Before they reach it, the challenge explores how security professionals can discover pages and files that are not linked from a website's homepage.

The investigation also demonstrates how an exposed configuration file can leak administrative credentials and potentially lead to unauthorized access.

### Learning Objectives

- Understand what hidden web pages and directories actually are.
- Learn the difference between dictionary attacks and pure brute-force.
- Use Gobuster to discover hidden directories and files.
- Identify exposed configuration files.
- Understand how leaked credentials can lead to administrative access.

### Tasks Covered

| Task | Topic | Description |
|---|---|---|
| 1 | Introduction | Scenario and environment setup |
| 2 | What Is a Hidden Folder, Really? | Hidden directories, dictionary attacks, and brute-force concepts |
| 3 | Brute-Forcing the Wareville Gazette | Gobuster scans, exposed configuration files, and admin panel investigation |

### Lab Environment

The challenge used two machines:

- **Lab Machine:** Hosted the target website.
- **AttackBox:** Provided the terminal and browser for security testing.

Both machines needed to be started from the TryHackMe room page.

---

## 2. Task 2 — What Is a Hidden Folder, Really?

### 2.1 Understanding Hidden Web Directories

A website's homepage is only one resource hosted on a web server. Other pages, directories, and configuration files may exist even if they are not linked from the homepage.

Examples include:

- Administrative login pages.
- Backup directories.
- Configuration files.
- Developer or testing pages.

These resources may not be visible to normal visitors, but they can still be accessible if someone knows or discovers their URLs.

**Important:** A hidden URL is not necessarily a protected URL.

### 2.2 Directory Brute-Forcing

Manually guessing URLs such as `/admin`, `/staff`, or `/backup` is possible, but it becomes inefficient when a website contains many potential directories.

Directory brute-forcing automates this process by sending requests using a list of commonly used directory and file names.

A tool such as Gobuster can help identify resources that are not publicly linked.

### 2.3 Dictionary Attack vs Pure Brute-Force

| Method | How It Works | Characteristics |
|---|---|---|
| **Dictionary Attack** | Tests a prepared list of realistic and commonly used names. | Faster and practical for common directory names. |
| **Pure Brute-Force** | Tests every possible combination within a defined character set and length. | Can be significantly slower because of the number of combinations. |

Gobuster's directory enumeration uses a wordlist to test possible paths.

---

## 3. Task 3 — Brute-Forcing the Wareville Gazette

### Step 1: Inspecting the Website

The first step was opening the target website in the AttackBox browser.

Target:

```text
http://<TARGET_IP>
```

**Screenshot — Wareville Gazette Homepage**

![Wareville Gazette homepage](images/day8-homepage.png)

**Observation:**

The website displayed an ordinary local news homepage with sections such as Home, Local, Sports, Opinion, and Weather.

There was no visible link to an administrative login page or staff dashboard.

This demonstrated why directory enumeration can be useful during an authorized security assessment.

### Step 2: Understanding Gobuster

Gobuster requires two main inputs for directory enumeration:

| Input | Purpose |
|---|---|
| Target URL | Specifies the website being tested. |
| Wordlist | Contains potential directory and file names to check. |

A wordlist is a plain-text file containing possible names, usually one entry per line.

Examples include:

```text
admin
login
backup
config
```

### Step 3: First Scan — Directory Discovery

The first Gobuster scan searched for common directories and files.

**Command:**

```bash
gobuster dir -u http://<TARGET_IP> -w /usr/share/wordlists/dirb/common.txt
```

**Command Breakdown:**

| Component | Meaning |
|---|---|
| `gobuster dir` | Starts directory and file enumeration. |
| `-u` | Specifies the target URL. |
| `-w` | Specifies the wordlist path. |

**Screenshot — First Gobuster Scan**

![First Gobuster scan](images/day8-gobuster1.png)

*One result line is intentionally hidden because it contains a room-specific answer.*

### Understanding HTTP Status Codes

The scan returned different HTTP status codes.

| Status Code | Meaning |
|---|---|
| `200` | The requested resource was found and returned successfully. |
| `301` | The resource redirects to another location. |
| `403` | Access to the requested resource is forbidden. |

**Observation:**

Among the discovered entries, one directory returned a redirect instead of an error.

Opening that location in the browser led to a staff login page for the Gazette's administrative panel.

This demonstrated how directory enumeration can uncover resources that are not linked from a website's homepage.

### Step 4: Second Scan — Discovering Exposed Files

The first scan focused on common directory and file names. The next scan also checked for files with the `.env` extension.

**Command:**

```bash
gobuster dir -u http://<TARGET_IP> -w /usr/share/wordlists/dirb/common.txt -x env
```

### Understanding the `-x` Flag

The `-x` option tells Gobuster to test specified file extensions.

For example, with `-x env`, Gobuster also checks possible filenames with `.env` appended.

Examples:

```text
config.env
backup.env
```

Configuration files can contain application settings, database credentials, API keys, and other sensitive information.

They should never be publicly accessible through a web server.

**Observation:**

The second scan discovered an exposed configuration file that returned HTTP status `200`.

This indicated that the file was accessible through the web server.

### Step 5: Inspecting the Exposed Configuration File

The discovered configuration file was opened in the browser.

**Screenshot — Configuration File Contents**

![Exposed config.env file](images/day8-configenv.png)

*The password value is intentionally hidden.*

**Observation:**

The file contained application configuration information, including:

- Application name.
- `CMS_USERNAME` value.
- `CMS_PASSWORD` value.

The exposed credentials represented a serious security weakness because sensitive authentication information was accessible without proper protection.

### Step 6: Investigating the Admin Panel

The credentials discovered in the configuration file were used within the authorized lab environment to access the Gazette's administrative login page.

**Screenshot — Admin Login Page**

![Admin login page](<img width="1815" height="1109" alt="day8-login" src="https://github.com/user-attachments/assets/b8c6f0b8-439f-4139-bc45-8baefe08347e" />
)

*The password field is hidden.*

After successful authentication, the staff dashboard became accessible.

**Screenshot — Staff Dashboard**

![Staff dashboard](images/day8-dashboard.png)

*The flag banner is intentionally hidden.*

**Observation:**

The dashboard displayed administrative information, including drafts, published articles, and pending reviews.

This demonstrated how an exposed configuration file could lead to administrative access when its credentials were still valid.

---

## 4. Attack Chain

The following diagram summarizes the sequence investigated during the lab:

```text
Website Homepage
       |
       v
Gobuster Scan #1
Directory Enumeration
       |
       v
Hidden Admin Login Page
       |
       v
Gobuster Scan #2
-x env
       |
       v
Exposed config.env
       |
       v
Sensitive Credentials Discovered
       |
       v
Administrative Authentication
       |
       v
Staff Dashboard Access
```

**Key Security Lesson:** Multiple small weaknesses can combine into a serious security issue.

---

## 5. Mistakes and Troubleshooting

| Observation | Lesson Learned |
|---|---|
| The first scan did not discover the `.env` file. | File extensions need to be included when searching for specific file types using `-x`. |
| The homepage did not show an admin link. | Resources can exist without being linked from the public website. |
| A configuration file was accessible through the browser. | Sensitive configuration files must not be exposed through the web root. |

---

## 6. Tools and Commands Used

### Gobuster

Used for directory and file enumeration during the authorized lab.

**First scan — Common directories and files**

```bash
gobuster dir -u http://<TARGET_IP> -w /usr/share/wordlists/dirb/common.txt
```

**Second scan — Including `.env` files**

```bash
gobuster dir -u http://<TARGET_IP> -w /usr/share/wordlists/dirb/common.txt -x env
```

### Other Tools

| Tool | Purpose |
|---|---|
| TryHackMe AttackBox | Provided the testing environment. |
| Gobuster | Performed directory and file enumeration. |
| Web Browser | Inspected the target website, configuration file, and admin interface. |

---

## 7. Defender's Perspective

This challenge highlighted several important defensive practices.

### 1. Never Rely on Hidden URLs

An administrative page should not be considered secure simply because it is not linked from the homepage.

Use proper authentication and authorization controls.

### 2. Protect Configuration Files

Files such as `.env`, `.bak`, and `.old` should not be publicly accessible.

Remove unnecessary files and ensure sensitive configuration data remains outside the web root.

### 3. Protect Credentials

Never store plaintext credentials in publicly accessible files.

Use secure secrets management, restrict access, and rotate credentials if exposure is suspected.

### 4. Monitor Enumeration Activity

Directory brute-forcing can generate a large number of requests in a short period.

Monitor web server logs for unusual request patterns and repeated attempts to access common administrative or configuration paths.

### 5. Apply Strong Authentication

Administrative accounts should use:

- Strong and unique passwords.
- Multi-Factor Authentication (MFA).
- Appropriate account permissions.
- Monitoring for suspicious login activity.

### 6. Restrict Administrative Access

Use network restrictions and appropriate access controls to reduce exposure of administrative interfaces.

---

## 8. Key Takeaways

- A hidden directory is not necessarily a protected directory.
- Directory brute-forcing automates the discovery of common web paths.
- Gobuster uses a target URL and wordlist for directory enumeration.
- Dictionary attacks test realistic names from a prepared list.
- Pure brute-force tests combinations within a defined search space.
- HTTP status codes such as `200`, `301`, and `403` provide useful information during enumeration.
- Gobuster's `-x` flag allows additional file extensions to be tested.
- Exposed configuration files can leak sensitive credentials.
- Weak file protection and credential management can lead to administrative access.
- Defensive monitoring and secure configuration are essential for web application security.

---

## 9. Conclusion

Day 8 helped me understand how directory brute-forcing works and how Gobuster can be used to discover hidden web resources during an authorized security assessment.

The most important part of the challenge was understanding how an exposed configuration file could reveal administrative credentials and create a path to unauthorized access.

My biggest takeaway is that security cannot depend on obscurity. Hidden directories, forgotten configuration files, and improperly protected credentials can create serious vulnerabilities.

This hands-on lab strengthened my understanding of web enumeration, information exposure, and the importance of secure web server configuration.

**Another day of learning, exploring, and strengthening my penetration testing fundamentals!**

---

## Author

**Maha Fatima**  
Junior Penetration Tester | Web App & AD Security

- GitHub: [maha27798](https://github.com/maha27798)
- LinkedIn: [Maha Fatima](https://www.linkedin.com/in/maha-fatima-cyberdesign/)

*Learning by doing. One challenge at a time. 🔐*
