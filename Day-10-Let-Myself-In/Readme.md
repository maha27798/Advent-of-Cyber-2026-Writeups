# Day 10 — Let Myself In: SQL Injection Authentication Bypass

| Detail | Information |
|---|---|
| **Platform** | TryHackMe |
| **Event** | Advent of Cyber 2026 — Day 10 |
| **Room** |Let Myself In: SQL Injection Authentication Bypass |
| **Category** | Web Application Security |
| **Lab Environment** | Browser-based (no AttackBox or VM required) |
| **Estimated Time** | 20 minutes |
| **Date Completed** | 12 December 2026 |
| **Topics** | SQL Injection, Authentication Bypass, OWASP Top 10 |

> **Disclaimer:** This write-up covers concepts and methodology only. The flag is intentionally redacted in the screenshot, in line with TryHackMe's rules.

---

## 1. Overview

In Day 10 of Advent of Cyber 2026, I explored an authentication bypass vulnerability in the Bank of Wareville's admin portal.

The GET Bandits had gained access to the portal without using valid credentials. The vulnerability involved **SQL Injection (SQLi)**, which allowed the login query to be manipulated through user input.

The objective was to understand how SQL injection can bypass authentication and how parameterised queries prevent this vulnerability.

### Learning Objectives

1. Understand authentication bypass and why login pages are common targets.
2. Understand SQL injection and its security impact.
3. Learn how a basic SQL injection payload can bypass a login.
4. Understand how parameterised queries prevent SQL injection.

### Lab Setup

The lab ran directly in the browser using the **View Site** button. No separate AttackBox or virtual machine was required.

---

## 2. Understanding Authentication Bypass

An **authentication bypass** occurs when an attacker gains access to an application or protected resource without providing valid authentication credentials.

Login pages are common targets because they protect sensitive resources such as:

- Admin dashboards
- Customer records
- Payment systems
- Internal application data

An authentication bypass can allow an attacker to access these resources by exploiting weaknesses in the application's authentication logic.

### Common Authentication Bypass Techniques

| Technique | How It Works |
|---|---|
| Default or weak credentials | Using credentials that were never changed, such as default administrator accounts. |
| Logic flaws | Exploiting missing login checks or manipulating application values. |
| Session and token attacks | Guessing, replaying, or forging session identifiers or authentication tokens. |
| **SQL Injection** | Manipulating a database query through input fields to alter authentication logic. |

### Real-World Relevance

Authentication bypass vulnerabilities are not limited to training labs.

For example, **CVE-2022-1388** affected F5 BIG-IP and allowed unauthenticated attackers to bypass authentication on the management interface.

SQL injection has also remained a significant web application security risk for decades.

---

## 3. Understanding SQL Injection

**SQL (Structured Query Language)** is used by applications to communicate with relational databases.

Web applications commonly use databases to store information such as usernames and passwords.

A typical login query might look like this:

```sql
SELECT * FROM users
WHERE username = 'mcskidy'
AND password = 'letmein';
```

The application checks whether a matching username and password exist in the database.

The problem occurs when an application directly combines user input with SQL commands without safely separating data from executable SQL.

An attacker may then manipulate the query through specially crafted input.

### How the SQL Injection Payload Works

The classic payload used in this lab was:

```sql
' OR 1=1 --
```

When entered into the username field, it changes the intended query structure:

```sql
SELECT * FROM users
WHERE username = '' OR 1=1 -- '
AND password = '';
```

### Payload Breakdown

| Component | Effect |
|---|---|
| `'` | Closes the original username string. |
| `OR 1=1` | Adds a condition that is always true. |
| `--` | Starts a SQL comment, causing the remaining query text to be ignored in the lab's SQL context. |

**Understanding Tautology**

A tautology is a condition that is always true.

For example:

```sql
1 = 1
```

Because this condition is always true, the injected condition can change the logic of the original authentication query.

The application may receive database results and incorrectly treat them as successful authentication.

---

## 4. Hands-on: Bypassing the Bank of Wareville Login

### Step 1: Observe the Normal SQL Query

I opened the vulnerable login page through the room's **View Site** button.

The page contained a Query Preview panel that displayed the SQL query being constructed as I entered information.

I first entered an ordinary username and password to observe how the application handled user input.

![Normal SQL query preview](day10-normal-query.png)

The query followed this structure:

```sql
SELECT * FROM users
WHERE username = '<username>'
AND password = '<password>';
```

**Observation:** User input was inserted directly into the SQL query inside quotation marks.

This revealed that the application was using an unsafe query-building approach.

### Step 2: Manipulate the Query Logic

Next, I tested a SQL injection payload in the username field.

The payload was designed to:

1. Close the original string.
2. Add an always-true condition using `OR 1=1`.
3. Comment out the remaining part of the query, including the password condition.

![SQL injection payload query preview](day10-payload-query.png)

**Observation:** The live Query Preview showed that the injected input changed the query structure and caused the password-checking portion to be treated as a comment.

This demonstrated how SQL injection can alter the logic of an authentication query.

### Step 3: Log In Successfully

After entering the crafted input, I clicked **Log In**.

![Authentication bypass dashboard](day10-dashboard.png)

<text color="secondary" size="sm">Note: The captured flag is hidden in the screenshot.</text>

**Result:** The application displayed the message:

`Authentication bypassed!`

The dashboard also displayed two additional sections:

**GET Bandits: Operation Files**

This section contained a log of endpoints the group had been probing across Wareville, including:

- Town Hall records
- TBFC HR portal
- Other application endpoints

The entries included the attack method and status.

**How to Fix This**

This section compared vulnerable query construction with a safer parameterised query approach.

---

## 5. How to Prevent SQL Injection

The dashboard demonstrated two different approaches to building SQL queries.

### Vulnerable Approach: String Concatenation

```python
query = "SELECT * FROM users WHERE username = '" + username + "' AND password = '" + password + "'"
cursor.execute(query)
```

**Problem:** User input becomes part of the SQL command itself.

An attacker can potentially manipulate the query by entering SQL syntax into an input field.

### Secure Approach: Parameterised Queries

```python
query = "SELECT * FROM users WHERE username = %s AND password = %s"
cursor.execute(query, (username, password))
```

**Why is this safer?**

Parameterised queries separate SQL instructions from user-supplied values.

The database treats user input as data rather than executable SQL.

A payload such as:

```sql
' OR 1=1 --
```

is treated as an input value instead of changing the query's authentication logic.

**Key lesson:** Parameterised queries (prepared statements) are the recommended primary defence against SQL injection.

---

## 6. Mistakes and Notes

| What Happened | What I Learned |
|---|---|
| My first ordinary login attempt failed, as expected. | This confirmed that the login form initially checked the supplied credentials normally. |
| I inspected the Query Preview before testing an injection. | Observing how input is inserted into a query helps identify unsafe query construction. |
| The crafted input changed the query logic. | Improper handling of user input can lead to authentication bypass. |

---

## 7. Tools Used

| Tool | Purpose |
|---|---|
| Web Browser | Accessing the vulnerable login page. |
| Built-in Query Preview | Observing how user input changes the SQL query. |

No separate terminal, AttackBox, or virtual machine was required.

---

## 8. Defender's Perspective

The following practices help prevent SQL injection and authentication-related vulnerabilities:

- **Use parameterised queries:** Never construct SQL statements by concatenating raw user input.
- **Avoid exposing internal query logic:** Database queries and implementation details should not be visible to ordinary users.
- **Validate input:** Apply appropriate input validation as an additional security layer.
- **Use least-privilege database accounts:** Limit the permissions available to application database users.
- **Deploy a WAF:** A Web Application Firewall can provide an additional layer of protection against common injection patterns.
- **Perform regular security testing:** Use code reviews, static analysis, and dynamic application security testing to identify unsafe query construction.
- **Keep third-party software updated:** Monitor security advisories and patch vulnerable software.

---

## 9. Key Takeaways

- An **authentication bypass** allows access without valid credentials by exploiting weaknesses in authentication logic.
- **SQL injection** occurs when untrusted input is interpreted as part of an SQL command.
- The payload `' OR 1=1 --` demonstrates how an injected always-true condition can alter a login query.
- A **tautology** is a condition that is always true.
- Unsafe string concatenation can expose applications to SQL injection.
- **Parameterised queries** separate user input from executable SQL and are the recommended primary defence.
- SQL injection remains an important vulnerability to understand when testing web applications.

---

## 10. What I Learned

Day 10 helped me understand how a vulnerable login form can allow authentication bypass through SQL injection.

I learned how user input can change SQL query logic, why tautologies matter in injection attacks, and how parameterised queries prevent input from being executed as SQL.

This practical exercise strengthened my understanding of web application security and secure database interaction.

---

**Author: Maha Fatima**

Junior Penetration Tester | Web App & AD Security

- GitHub: https://github.com/maha27798
- LinkedIn: https://www.linkedin.com/in/maha-fatima-cyberdesign/

*Learning by doing. One challenge at a time. 🔐*
