# TryHackMe Advent of Cyber 2026 – Day 7

## Home (Page) Alone: How the Web Works

| Detail | Information |
|---|---|
| **Platform** | TryHackMe |
| **Event** | Advent of Cyber 2026 |
| **Day** | Day 7 |
| **Category** | Web Fundamentals |
| **Type** | Walkthrough |
| **Estimated Time** | 30 minutes |
| **Date Completed** | December 11, 2026 |
| **Environment** | Interactive in-browser lab |
| **Tags** | `web` `html` `css` `javascript` `http` `dns` `phishing` `aoc2026` |

> **Disclaimer:** This write-up covers concepts and methodology only. Room-specific answers and flags are intentionally omitted or redacted.

---

## 1. Overview

Day 7 of TryHackMe Advent of Cyber 2026 focused on understanding how websites are built and how browsers communicate with web servers.

Following the phishing investigation from Day 6, McSkidy examines the link included in the suspicious email. By inspecting the phishing website, its source code and its HTTP traffic, the investigation moves closer to identifying the attackers.

### Learning Objectives

- Understand the building blocks of a web page: HTML, CSS and JavaScript.
- Explore how the World Wide Web works.
- Understand DNS resolution and HTTP communication.
- Investigate a suspicious URL and phishing website.

### Tasks Covered

| Task | Topic | Description |
|---|---|---|
| 1 | Introduction | Scenario and learning objectives |
| 2 | How a Web Page Is Made | HTML, CSS, JavaScript and phishing page inspection |
| 3 | GET Bandits and Their Site | DNS, HTTP requests and responses |

### Lab Environment

The challenge provided an interactive viewer called **How Websites Really Work**.

It included three tabs:

- **The Site:** What the victim sees.
- **The Code:** What the developer sees.
- **The Request:** What the analyst sees.

No AttackBox or virtual machine was required.

---

## 2. Task 2 – How a Web Page Is Made

### 2.1 The Three Pillars of a Web Page

A website commonly uses three core technologies:

| Technology | Role | Examples |
|---|---|---|
| **HTML** | Structure and content | `<h1>`, `<p>`, `<img>`, `<form>` |
| **CSS** | Visual styling and layout | Colours, fonts, backgrounds |
| **JavaScript** | Behaviour and interactivity | Animations, pop-ups, interactive features |

A basic HTML document contains:

- `<html>` – The root element.
- `<head>` – Contains metadata, page title, styles and scripts.
- `<body>` – Contains the content displayed in the browser.

The browser processes these elements to render the web page.

### 2.2 Tab 1 – What the Victim Sees

The phishing portal appeared as a corporate HR website called **TBFC Holiday Gift Portal**.

It used a clean, festive design and displayed the victim's name in a pre-filled field, making the page appear personalised and legitimate.

The form requested:

- Department or team.
- Systems and applications used daily.
- Current system password.
- Security tools used by the team.

A **Claim My Gift** button was provided to submit the information.

**Screenshot:** ![site](day7-site.png)


### 2.3 Tab 2 – What the Developer Sees

Inspecting the HTML source revealed how the phishing page was constructed.

| Code Element | Purpose | Security Significance |
|---|---|---|
| `<!DOCTYPE html>` | Declares the document as HTML | Helps the browser render the page correctly |
| `<style>` | Contains CSS rules | Creates the professional HR portal appearance |
| `<form method="POST" action="/submit">` | Submits form data to `/submit` using POST | Reveals the form submission destination |
| `<input type="text" value="...">` | Creates a pre-filled text field | Supports victim personalisation |
| `<input type="password">` | Creates a password input field | Indicates credential collection |
| `<button type="submit">` | Submits the form | Triggers the form request |

**Screenshot:** 
![code](day7-code.png)

*One room-specific value is intentionally hidden.*

### 2.4 What the Attackers Want

When a victim submits the form, the entered information is sent to the server through the form's POST request.

The collected information could reveal:

- Employee roles and departments.
- Systems and applications used by employees.
- Security tools installed in the organisation.
- Account passwords.

This represents **reconnaissance and credential harvesting**.

The information could help attackers understand the organisation and prepare further attacks.

### 2.5 Phishing Indicators

The page contained several suspicious characteristics:

1. It requested a system password through a holiday gift form.
2. It asked about internal systems and security tools, which were unrelated to claiming a gift.
3. It used an invented IT-related explanation to make the request appear legitimate.
4. It was reached through an unexpected email containing an attractive offer.

**Key lesson:** A professional-looking website is not necessarily trustworthy.

---

## 3. Task 3 – GET Bandits and Their Site

The challenge introduced two suspected attackers, **Echo and Techno**, known as the GET Bandits.

This task explored how browsers reach websites and exchange information with web servers.

### 3.1 How a Browser Reaches a Website

A browser follows a sequence of steps when accessing a website:

1. The user clicks or enters a URL.
2. The browser requests DNS resolution for the domain.
3. The DNS resolver returns the corresponding IP address.
4. The browser connects to the server using that IP address.
5. The browser sends an HTTP request for the required resource.
6. The server returns an HTTP response containing the requested content.

**DNS (Domain Name System)** translates human-readable domain names into IP addresses that computers use to communicate.

**Screenshot:** ![request](day7-request.png)


### 3.2 HTTP Request

An HTTP request is sent from the browser to the web server.

| Request Component | Meaning |
|---|---|
| `GET /confirm HTTP/1.1` | Specifies the HTTP method and requested resource |
| `Host: ...` | Identifies the requested domain |
| `User-Agent: ...` | Describes the browser and operating system |
| `Accept: text/html` | Indicates the content formats accepted by the browser |

### 3.3 HTTP Response

The server sends an HTTP response after receiving the request.

| Response Component | Meaning |
|---|---|
| Status line | Contains the HTTP status code |
| `Content-Type: text/html` | Indicates that the response contains HTML |
| `Content-Length` | Specifies the response body size in bytes |
| `Set-Cookie: ...; HttpOnly` | Sets a cookie; `HttpOnly` prevents JavaScript access to that cookie |
| Body | Contains the returned HTML content |

Some common HTTP status codes include:

- **200 OK:** The request succeeded.
- **404 Not Found:** The requested resource could not be found.

### 3.4 HTTP Methods

| Method | Purpose |
|---|---|
| **GET** | Retrieves a resource or web page |
| **POST** | Sends data to a server, such as form submissions |
| **DELETE** | Requests deletion of a resource |

### GET vs POST in the Phishing Scenario

The attack involved two important requests:

1. **GET:** The victim's browser requested the phishing page.
2. **POST:** After clicking **Claim My Gift**, the browser submitted the entered information to the server.

This demonstrates how a malicious form can collect sensitive information.

### 3.5 HTTP vs HTTPS

HTTPS is the secure version of HTTP. It uses encryption to protect communication between the browser and server.

However, HTTPS does not prove that a website is legitimate.

A phishing website can also use HTTPS and display a padlock icon.

**Security lesson:** Always verify the domain and legitimacy of a website rather than relying only on its HTTPS connection.

---

## 4. What an Analyst Learns from the Request Tab

The Request tab provided information useful for investigating the suspicious website.

| Information | Why It Matters |
|---|---|
| Domain name | Helps identify and investigate the website |
| Resolved IP address | Can support blocking and infrastructure investigation |
| User-Agent | Helps identify the visitor's browser and operating system |
| HTTP status code | Indicates how the server handled a request |
| POST request to `/submit` | Reveals the form submission endpoint |

These details can help analysts investigate suspicious web activity and understand where submitted information is being sent.

---

## 5. Notes and Observations

- The challenge used a saved copy of the phishing page because the original website had already been disabled.
- Preserving copies of malicious websites can help investigators analyse evidence after a live site becomes unavailable.
- Inspecting the page source revealed suspicious form behaviour that was not necessarily obvious from the visual design.

---

## 6. Tools Used

| Tool | Purpose |
|---|---|
| How Websites Really Work viewer | Inspected the website, HTML source and HTTP communication |
| Browser | Viewed the rendered page and explored its underlying code |

---

## 7. Defender's Perspective

This challenge highlighted several important web security practices.

**1. Never enter passwords through unexpected email links**

Legitimate HR and IT teams should not request account passwords through gift forms or similar pages.

**2. Verify website domains**

Check the complete domain before entering sensitive information. Be cautious of lookalike domains.

**3. Inspect suspicious page source**

During an investigation, examine:

- Password input fields such as `type="password"`.
- Form submission methods such as `POST`.
- Form action destinations.
- Unexpected collection of personal or organisational information.

**4. Block malicious infrastructure**

Once confirmed, malicious domains and IP addresses can be investigated and blocked through appropriate DNS and firewall controls.

**5. Monitor web traffic**

Unusual POST requests, suspicious endpoints and unexpected response patterns may provide useful indicators during log analysis.

**6. Use Multi-Factor Authentication**

MFA adds another layer of protection if a password is compromised.

**7. Train employees**

Help staff recognise urgency, suspicious rewards, unexpected links and requests for credentials.

---

## 8. Key Takeaways

- HTML provides the structure of a web page.
- CSS controls its appearance.
- JavaScript adds behaviour and interactivity.
- DNS translates domain names into IP addresses.
- HTTP requests and responses enable browser-server communication.
- GET retrieves resources, while POST commonly submits data.
- HTTP headers and status codes provide useful information for analysts.
- HTTPS encrypts communication but does not guarantee that a website is legitimate.
- Inspecting HTML source can reveal suspicious form fields and submission destinations.
- A phishing website can imitate a trusted organisation using basic web technologies.

---

## 9. Conclusion

Day 7 helped me understand how websites are constructed and how browsers communicate with web servers.

By examining the TBFC Holiday Gift Portal through its visual interface, HTML source and HTTP requests, I learned how a convincing phishing page can collect sensitive information.

My biggest takeaway was that website appearance alone cannot establish trust. Understanding HTML forms, DNS resolution, HTTP methods and request headers gives security analysts valuable insight into how web-based attacks operate.

**Another day of learning, investigating and strengthening my web security fundamentals!**

---

## Author

**Maha Fatima**

Junior Penetration Tester | Web App & AD Security

- GitHub: [https://github.com/maha27798](https://github.com/maha27798)
- LinkedIn: [https://www.linkedin.com/in/maha-fatima-cyberdesign/](https://www.linkedin.com/in/maha-fatima-cyberdesign/)

*Learning by doing. One challenge at a time. 🔐*
