
# Day 09 — Next Door Neighbour: Exploiting an IDOR

| Detail | Information |
|---|---|
| **Platform** | TryHackMe |
| **Event** | Advent of Cyber 2026 — Day 9 |
| **Room** | Next Door Neighbour: Exploiting an IDOR |
| **Category** | Web Application Security |
| **Lab Environment** | AttackBox + Target Machine |
| **Estimated Time** | 60 minutes |
| **Date Completed** | 12 December 2026 |
| **Topics** | IDOR, Authentication, Authorisation, Enumeration |

> **Disclaimer:** This write-up covers the concepts and methodology learned during the authorised TryHackMe lab. The exact parameter name and flag are intentionally omitted, and sensitive values are redacted in screenshots.

---

## 1. Overview

In Day 9 of Advent of Cyber 2026, I explored an **Insecure Direct Object Reference (IDOR)** vulnerability in a fictional subscriber portal belonging to the Wareville Gazette.

The scenario involved a subscriber portal containing personal information, including names, email addresses, delivery addresses, and private account notes.

The objective was to understand how an attacker could access another subscriber's information by modifying a reference in the URL when the application failed to enforce proper authorisation checks.

### Learning Objectives

1. Understand what IDOR is and why it occurs.
2. Identify object references in URL parameters.
3. Understand how modifying an identifier can expose another user's data.
4. Learn how enumeration can increase the impact of an IDOR vulnerability.
5. Understand why Base64 encoding and random identifiers are not complete security fixes.

### Lab Setup

- Target machine: Subscriber portal.
- AttackBox: Browser and terminal.
- Both machines were started from the TryHackMe room.

---

## 2. Understanding IDOR

**IDOR (Insecure Direct Object Reference)** is an access-control vulnerability that occurs when an application exposes a direct reference to an object, such as a user ID or account number, without properly verifying whether the requester has permission to access it.

### Simple Example

Imagine a website displaying account information through a URL containing an account identifier.

If the application trusts the supplied identifier without checking account ownership, a user may be able to change the value and access another person's information.

### Coat-Check Analogy

Imagine a hotel coat-check service:

- You receive ticket number 42 for your coat.
- A secure attendant verifies that the ticket belongs to you.
- An insecure attendant simply retrieves whichever coat number you request.

IDOR works similarly: the application retrieves an object without checking whether the current user is authorised to access it.

---

## 3. Task 2 — Finding and Exploiting the IDOR

### Step 1: Log in to the Subscriber Portal

I signed in using the subscriber credentials provided by the lab.

After authentication, the portal displayed my account information, including:

- Name
- Subscription type
- Email address
- Delivery address
- Private Account Notes

![Subscriber login page](day9-login.png)

*Note: The password field is hidden.*

### Step 2: Inspect the URL

Instead of focusing only on the webpage, I inspected the browser's address bar.

The URL followed this general structure:

```text
http://<TARGET_IP>/account.php?<parameter>=54
```

The value `54` represented my account's identifier.

**Understanding URL Parameters**

- Everything before `?` identifies the requested page.
- Everything after `?` contains query parameters.
- Parameters use `name=value` pairs to pass information to the application.

The observation raised an important question: was the application checking whether the requested account actually belonged to the logged-in user?

![My subscriber account](day9-own-account.png)

*Note: Part of the address bar is hidden to avoid revealing the room answer.*

### Step 3: Modify the Identifier

I changed the account identifier in the browser's address bar and loaded the page again.

**Result:** The application displayed a different subscriber's account information, including private details.

This demonstrated that the application was not properly checking account ownership before returning the requested record.

No additional authentication was requested.

### Step 4: Enumeration

**Enumeration** is the process of systematically testing values to discover accessible resources or information.

In this lab, changing the account identifier demonstrated how multiple records could potentially be exposed.

The lowest account identifier belonged to the Gazette's Head of Security.

![Head of Security account](day9-security-account.png)

*Note: The relevant identifier and flag/recovery-key information are hidden.*

The account's private notes contained internal observations about the ongoing attacks on Wareville, concerns previously raised with the council, and a flag.

This demonstrated how a simple access-control weakness could expose sensitive internal information.

---

## 4. Authentication vs Authorisation

One of the most important lessons from this room was understanding the difference between authentication and authorisation.

| Concept | Question | Purpose |
|---|---|---|
| **Authentication** | Who are you? | Verifies the user's identity. |
| **Authorisation** | What are you allowed to access? | Determines whether the user has permission to access a resource. |

The portal successfully authenticated my account but failed to enforce proper authorisation.

It confirmed that I was logged in, then trusted the identifier supplied in the URL.

**Key lesson:** Being authenticated does not automatically mean a user is authorised to access every resource in an application.

The application must verify permissions for every relevant request.

---

## 5. Task 3 — Why Hiding the Number Is Not a Fix

The room introduced two approaches developers might mistakenly consider sufficient protection.

### Attempt 1: Base64 Encoding

A developer might encode an identifier instead of exposing its original numeric value.

For example:

```text
54 → NTQ=
```

However, **Base64 is encoding, not encryption**. It does not protect information with a secret key and can easily be reversed.

Example:

```bash
echo "NTQ=" | base64 -d
```

Output:

```text
54
```

An attacker can decode the identifier and understand its original value.

Therefore, Base64 encoding does not prevent IDOR.

### Attempt 2: Random Identifiers

Another approach is to replace sequential account numbers with long, randomly generated identifiers.

This makes guessing identifiers more difficult because an attacker cannot simply increment a number.

However, random identifiers are not a replacement for access-control checks.

If an identifier is leaked through a shared link, forwarded email, or another source, an unauthorised user may still access the associated record if the application does not verify permissions.

**Key lesson:** Making an identifier difficult to guess does not make the resource access secure.

### The Correct Fix

The application must enforce authorisation on the server.

Before returning a requested record, the server should verify that the authenticated user has permission to access that specific object.

This check must happen on every relevant request, not just when the user logs in.

---

## 6. Attack Chain

The lab demonstrated the following sequence:

```text
Login using valid subscriber credentials
              |
              v
       Own account loads
              |
              v
   Inspect the URL parameter
              |
              v
  Modify the account identifier
              |
              v
Another subscriber's private data loads
              |
              v
     Explore accessible records
              |
              v
  Discover the Head of Security account
              |
              v
       Internal notes exposed
```

---

## 7. Mistakes and Lessons Learned

| Observation | What I Learned |
|---|---|
| Initially assumed that logging in restricted access to my own account. | Authentication and authorisation are separate security controls. |
| Inspected the page but initially overlooked the URL. | URL parameters can reveal how an application references objects. |
| Modified the identifier and observed another account. | Missing server-side access-control checks can expose private records. |

---

## 8. Tools and Commands Used

| Tool / Command | Purpose |
|---|---|
| Web Browser | Accessing the subscriber portal and inspecting URL parameters. |
| Browser Address Bar | Modifying the account identifier during the authorised lab. |
| `base64 -d` | Decoding a Base64-encoded value. |
| CyberChef | Alternative tool for decoding Base64 values. |

---

## 9. Defender's Perspective

Developers and security teams can reduce IDOR risks through the following practices:

- **Enforce server-side authorisation:** Verify that the authenticated user has permission to access the requested object.
- **Check every request:** Do not assume that a successful login grants access to every account or resource.
- **Avoid relying on hidden identifiers:** Base64 encoding and random identifiers do not replace proper access control.
- **Monitor suspicious activity:** Detect repeated requests involving sequential identifiers or unusual access patterns.
- **Apply least privilege:** Give users and staff access only to the resources required for their responsibilities.
- **Perform security testing:** Test access to other users' records using separate test accounts and sessions.

---

## 10. Key Takeaways

- **IDOR** stands for Insecure Direct Object Reference.
- Authentication verifies identity, while authorisation verifies permissions.
- Modifying a URL parameter can expose another user's information when access controls are missing.
- Enumeration can increase the impact of an IDOR vulnerability.
- Base64 is encoding, not encryption.
- Random identifiers make guessing harder but do not prevent unauthorised access.
- The effective solution is proper server-side authorisation on every relevant request.

---

## 11. What I Learned

Day 9 helped me understand how a seemingly small mistake in access-control logic can create a serious web application security vulnerability.

I learned to inspect URL parameters, distinguish authentication from authorisation, and recognise why object ownership must be verified on the server.

This was a useful practical lesson in identifying broken access control — an important area of web application penetration testing.

---

**Author: Maha Fatima**

Junior Penetration Tester | Web App & AD Security

- GitHub: https://github.com/maha27798
- LinkedIn: https://www.linkedin.com/in/maha-fatima-cyberdesign/

*Learning by doing. One challenge at a time. 🔐*
