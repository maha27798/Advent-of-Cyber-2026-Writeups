# TryHackMe Advent of Cyber 2026 – Day 5

## OSINT: Nothing Was Stolen

| Detail | Information |
|---|---|
| **Platform** | TryHackMe |
| **Event** | Advent of Cyber 2026 |
| **Day** | Day 5 |
| **Task** | Nothing Was Stolen |
| **Category** | Open Source Intelligence (OSINT) |
| **Difficulty** | Beginner |
| **Date Completed** | December 11, 2026 |
| **Tools** | Firefox, Linux Terminal, ExifTool |

> **Disclaimer:** This write-up documents the methodology and concepts learned during the lab. Room-specific answers are intentionally omitted, and sensitive information is redacted in screenshots.

---

## 1. Overview

Day 5 of TryHackMe Advent of Cyber 2026 introduced me to **Open Source Intelligence (OSINT)** through the task *Nothing Was Stolen*.

This challenge demonstrated how attackers can collect publicly available information and combine seemingly harmless details to build a detailed profile of an individual.

The investigation focused on a fictional newspaper called the **Wareville Gazette**.

The objective was to understand how information exposed through public webpages, website directories and document metadata could help an attacker create convincing phishing emails.

### What I Learned

- How to gather information from public websites.
- How to inspect `robots.txt`.
- How to identify unlinked website directories.
- How to extract document metadata using ExifTool.
- How usernames can be correlated with publicly available information.
- How OSINT can support targeted phishing attacks.

---

## 2. Lab Environment

| Component | Details |
|---|---|
| Platform | TryHackMe |
| Machine | AttackBox |
| Browser | Firefox |
| Terminal | Linux |
| Target | `http://<TARGET_IP>` |

**Note:** The target IP can change whenever a new machine session is started. Always use the current IP displayed in the TryHackMe room.

---

## 3. Investigation Methodology

The investigation followed four main stages:

| Stage | Information Source | Finding |
|---|---|---|
| 1 | Public staff page | Employee names, roles and email format |
| 2 | `robots.txt` | Unlinked archive directory |
| 3 | Contributor archive | Usernames and personal biographies |
| 4 | PDF metadata | Document author's username |

---

## 4. Step 1 – Exploring the Public Website

**Action:** Opened the target website in Firefox.

```text
http://<TARGET_IP>
```

### Observation

The website represented a local newspaper called the **Wareville Gazette**.

Its navigation included:

- Front Page
- Our Team
- Harbour
- Town Council
- Notices

The articles displayed author names and professional roles, such as Features Editor and Harbour Correspondent.

I also explored the **Our Team** page, which listed employee names, job titles and work email addresses.

From the available email addresses, I identified the organisation's email naming convention:

```text
firstname.lastname@domain
```

### Security Insight

Public staff directories can unintentionally provide attackers with useful reconnaissance information.

Knowing employee names, roles and email formats makes it easier to identify potential phishing targets and create convincing messages.

---

## 5. Step 2 – Inspecting robots.txt

**Action:** Navigated to the following path:

```text
http://<TARGET_IP>/robots.txt
```

### Observation

The file contained the following entries:

```text
User-agent: *
Allow: /
Disallow: /archive/
```

### Understanding the Entries

| Entry | Explanation |
|---|---|
| `User-agent: *` | Applies the rules to all web crawlers |
| `Allow: /` | Allows crawling of the website by default |
| `Disallow: /archive/` | Requests crawlers not to index the archive directory |

### What Is robots.txt?

`robots.txt` is a publicly accessible text file that provides instructions to search engine crawlers.

It does not provide authentication or access control.

Anyone can open the file and attempt to visit the paths listed inside it.

### Security Insight

A directory excluded from search engine indexing is not necessarily private.

Sensitive resources must be protected through proper access controls rather than relying on `robots.txt`.

---

## 6. Step 3 – Exploring the Unlinked Archive

**Action:** Visited the directory discovered through `robots.txt`.

```text
http://<TARGET_IP>/archive/
```

### Observation

The page was titled **Contributor Archive**.

It contained:

- Contributor usernames.
- Personal biographies.
- Professional roles.
- Employment information.
- Personal interests.
- Filed documents.
- An Annual Report 2025 PDF.

The page also displayed the newspaper's address and telephone number.

The archive was not linked through the main navigation, but it was still publicly accessible without authentication.

I downloaded the Annual Report PDF for further investigation.

### Security Insight

A webpage does not become private simply because it is not linked from the main website.

Unlinked directories can still expose information if they are publicly accessible without authentication.

---

## 7. Step 4 – Extracting PDF Metadata with ExifTool

**Action:** Opened the AttackBox terminal and navigated to the Downloads directory.

```bash
cd Downloads
```

Listed the downloaded files:

```bash
ls
```

Then inspected the PDF metadata:

```bash
exiftool WarevilleGazetteAnnualReport2025.pdf
```

### What Is Metadata?

Metadata is information stored inside a file that describes the file itself.

For example:

- Author information.
- Software used to create the document.
- Creation date.
- Modification date.
- Document title.
- File format.

This information may not be visible when someone simply opens the document.

### Important Metadata Fields

| Field | Observation | Security Relevance |
|---|---|---|
| Author | Username | May reveal the author's computer account |
| Creator / Producer | Microsoft Word | Identifies document creation software |
| Create Date | November 2025 | Indicates document creation time |
| Modify Date | November 2025 | Provides modification information |
| Subject | Circulation and readership review | Describes document purpose |
| Title | Wareville Gazette Annual Report 2025 | Identifies the document |
| PDF Version | 1.3 | Identifies file format version |
| Page Count | 1 | Shows document length |

### Key Finding

The PDF's Author field contained a username rather than a person's display name.

This demonstrated how document metadata can unintentionally expose information about the person who created a file.

---

## 8. Step 5 – Username Correlation

### Concept

Username correlation is an OSINT technique used to identify potentially related online accounts by comparing usernames across different public sources.

Tools such as:

- **Sherlock**
- **WhatsMyName**

can help automate username searches across supported websites.

### Action

I compared the username extracted from the PDF metadata with the usernames listed on the Contributor Archive page.

### Observation

The username matched a contributor entry.

That entry provided additional information about the individual's identity, professional role and interests.

### Information Collected

| Information | Source |
|---|---|
| Name | Contributor Archive and staff page |
| Job role | Website articles and staff page |
| Work email format | Staff page |
| Computer username | PDF metadata |
| Personal details | Contributor biography |

This showed how separate pieces of publicly available information could be connected to build a more complete profile.

---

## 9. Putting the Investigation Together

The investigation demonstrated the following OSINT workflow:

```text
Public Staff Page
       |
       v
Employee Names, Roles and Email Format
       |
       v
robots.txt
       |
       v
Unlinked Archive Directory
       |
       v
Contributor Usernames and Biographies
       |
       v
Downloaded PDF
       |
       v
ExifTool Metadata Extraction
       |
       v
Username Correlation
       |
       v
Detailed Employee Profile
       |
       v
Potential Targeted Phishing
```

No password was guessed and no system exploitation was required.

The information was gathered from publicly accessible sources.

This is what makes OSINT valuable for reconnaissance and important for defensive security.

---

## 10. Challenges and Troubleshooting

| Challenge | Solution / Learning |
|---|---|
| Target machine session expired | Restarted the machine and used the newly assigned IP |
| Website stopped loading | Checked the active machine session and target IP |
| AttackBox daily time limit | Saved observations and screenshots during the lab |
| PDF metadata was not visible normally | Used ExifTool to inspect the document |

### Useful Commands

| Command | Purpose |
|---|---|
| `cd Downloads` | Navigate to Downloads |
| `ls` | List directory contents |
| `exiftool filename.pdf` | Extract PDF metadata |

---

## 11. Tools Used

| Tool | Purpose |
|---|---|
| Firefox | Website reconnaissance |
| Linux Terminal | Command-line operations |
| ExifTool | Metadata extraction |
| Sherlock | Username investigation |
| WhatsMyName | Username correlation |

Sherlock and WhatsMyName were discussed as username investigation tools; the main hands-on metadata extraction in this walkthrough used ExifTool.

---

## 12. Defender's Perspective

This lab also highlighted several important security practices.

### 1. Review Public Staff Information

Avoid exposing unnecessary employee details and direct contact information.

### 2. Protect Sensitive Directories

Never rely on `robots.txt` or hidden links to protect private resources. Use authentication and authorization.

### 3. Remove Document Metadata

Inspect documents before publishing them.

For example, ExifTool supports metadata removal:

```bash
exiftool -all= document.pdf
```

Use this carefully on a copy of the original file and verify the output before publication.

### 4. Avoid Unnecessary Username Exposure

Do not expose internal usernames in public documents or websites.

### 5. Limit Personal Information

Review staff biographies to avoid publishing unnecessary personal details.

### 6. Improve Phishing Awareness

Train employees to recognise personalised phishing attempts based on publicly available information.

### 7. Conduct Regular OSINT Assessments

Organisations should periodically review what information an external person can discover about them.

---

## 13. Key Takeaways

- OSINT begins with collecting publicly available information.
- Information does not need to be stolen to create a security risk.
- `robots.txt` is not an access-control mechanism.
- Unlinked directories may remain publicly accessible.
- Document metadata can reveal usernames and other information.
- Username correlation can connect information from multiple sources.
- Small details can combine into a convincing phishing profile.
- Organisations should review their public information exposure.

---

## 14. Conclusion

This challenge helped me understand that cybersecurity is not limited to exploiting vulnerabilities or breaking into systems.

Sometimes, the most useful intelligence comes from information that is already publicly available.

By exploring public webpages, inspecting `robots.txt`, examining PDF metadata and correlating usernames, I learned how attackers can build detailed profiles without directly compromising a system.

It also reinforced the importance of information disclosure prevention, metadata hygiene and phishing awareness.

**Another step forward in my cybersecurity learning journey!**

---

## Author

**Maha Fatima**

Junior Penetration Tester | Web App & AD Security

- GitHub: [https://github.com/maha27798](https://github.com/maha27798)
- LinkedIn: [https://www.linkedin.com/in/maha-fatima-cyberdesign/](https://www.linkedin.com/in/maha-fatima-cyberdesign/)

*Learning by doing. One challenge at a time. 🔐*
