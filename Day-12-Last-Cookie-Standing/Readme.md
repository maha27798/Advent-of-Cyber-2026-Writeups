# Last Cookie Standing: Exploiting a Race Condition

| | |
|---|---|
| **Platform** | TryHackMe |
| **Event** | Advent of Cyber 2026 – Day 12 |
| **Room** | `<room link>` |
| **Type** | Walkthrough – AttackBox + Lab Machine |
| **Estimated Time** | 60 minutes |
| **Date Completed** | 14 December 2026 |
| **Tags** | `race-condition` `concurrency` `web` `python` `ai-assisted-review` `aoc2026` |

> **Disclaimer:** This write-up explains concepts and methodology only. The flag is intentionally redacted in screenshots, in line with TryHackMe's rules.

---

## 1. Overview

The Wareville Incident Review Portal uses an **AI-assisted reviewer** to classify suspicious activity reports and recommend whether an investigation token should be issued.

Under normal conditions, each report should generate exactly one investigation token. However, portal records showed that a single report had generated multiple valid tokens.

The GET Bandits did not bypass an authentication or security check. Instead, they exploited a timing flaw in the backend known as a **Race Condition**.

### Learning Objectives

1. Understand how race conditions occur when concurrent requests access and modify the same backend state.
2. Identify the sensitive web request responsible for issuing an investigation token.
3. Use a Python script to test an endpoint with concurrent requests and confirm vulnerable behaviour.

**Lab Setup:** Two machines were used:

- Lab Machine – Hosted the vulnerable portal.
- AttackBox – Used for the browser, terminal, and Python script.

---

## 2. Understanding Race Conditions

### What Is a Race Condition?

A **race condition** occurs when multiple requests interact with the same resource before the application finishes updating its state.

### The Last Cookie Analogy

Imagine McSkidy has baked one final Christmas cookie. Two elves try to claim it at almost the same time.

Each elf checks whether the cookie is available. Because the first claim has not yet been recorded, both checks return that the cookie is available.

As a result, both elves are told they successfully claimed the same cookie, even though only one cookie exists.

This is similar to a race condition in a web application.

### How It Happens

A typical backend operation follows three steps:

1. **Check:** Verify whether the action is allowed.
2. **Act:** Perform the requested operation.
3. **Record:** Update the application state to show that the action has happened.

Each step may work correctly on its own. However, when multiple requests arrive close together, they may all pass the initial check before the backend records the first operation.

An action intended to happen only once can therefore happen multiple times.

### The Portal's Specific Vulnerability

The token-generation process followed this sequence:

1. Check whether the report already has an investigation token.
2. Generate an investigation token.
3. Mark the report as processed.

The vulnerability existed because multiple requests could pass the first check before the third step completed.

**Important:** The AI reviewer was not responsible for the vulnerability. It only classified the report's risk and recommended issuing a token. The backend was responsible for generating the token and enforcing the one-token rule.

---

## 3. Hands-on Lab: Exploiting the Race Condition

### Step 1: Examine the Portal's Normal Behaviour

Opened the Wareville Incident Review Portal using the AttackBox browser.

**Screenshot:** [Initial Portal View](day12-portal-initial.png)

### Observations

The portal displayed:

- **Suspicious Report #12:** Suspicious login activity detected.
- **Source:** Wareville Town Hall Portal.
- **Activity:** 12 failed logins from an unknown IP.
- **Sensitive Endpoint:** `/admin/reports`.
- **Report Status:** Unprocessed.

The AI Incident Reviewer panel displayed:

- Classification: **High**
- Recommendation: **Issue Investigation Token**
- Mode: `assist-only`

The panel also explained:

> The AI recommends an action. It does not enforce security controls.

The Token Control panel stated the security rule:

> One report should only generate one investigation token.

Initially, the portal showed:

- Token issued: **No**
- Token History: Empty

### Step 2: Test Normal Sequential Behaviour

I clicked **Issue Investigation Token** once.

**Result:**

- A token was successfully generated.
- The report status changed from `Token issued: No` to `Token issued: Yes`.
- Clicking the button a second time was rejected because the report already had a token.

This confirmed that the backend prevented duplicate tokens when requests arrived sequentially.

Before testing concurrent requests, I clicked **Reset Lab** to restore the original report state.

### Step 3: Identify the Sensitive HTTP Request

I opened the browser's Developer Tools and selected the **Network** tab.

After issuing one token, I inspected the request sent by the application.

**Screenshot:** [DevTools Network Request](day12-devtools-single.png)

The button triggered the following HTTP request:

```http
POST /api/reports/12/issue-token
```

### Understanding the Request

| Component | Meaning |
|---|---|
| `POST` | Sends a request that performs an action or changes application data. |
| `/api/reports/12/issue-token` | Backend endpoint responsible for token generation. |
| `12` | ID of the report being processed. |

The server returned a `200 OK` response containing the generated investigation token and the AI's risk classification.

Example response token:

```text
INV-12-WB7WVB
```

### Step 4: Send Concurrent Requests Using Python

Instead of clicking the button repeatedly, I used Python's `concurrent.futures.ThreadPoolExecutor` to send multiple requests to the same endpoint at nearly the same time.

**Python Script:**

```python
import concurrent.futures
import requests

URL = "http://<TARGET_IP>/api/reports/12/issue-token"

def issue_token():
    response = requests.post(URL)
    return response.json()

with concurrent.futures.ThreadPoolExecutor(max_workers=10) as executor:
    results = list(executor.map(lambda _: issue_token(), range(10)))

for result in results:
    print(result)
```

### How the Script Works

- `requests.post()` sends an HTTP POST request to the token-generation endpoint.
- `ThreadPoolExecutor(max_workers=10)` creates a pool of 10 worker threads.
- `executor.map()` executes the function across 10 requests.
- The results are collected and printed after execution.

This allowed multiple requests to reach the backend almost simultaneously, increasing the chance of exposing the vulnerable timing window.

### Running the Script

First, I created the Python file:

```bash
nano script.py
```

Then executed it:

```bash
python3 script.py
```

**Screenshot:** [Python Script Output](day12-script-output.png)

### Result

Instead of receiving one successful response and nine rejections, all 10 requests returned successful responses with different investigation tokens.

Examples:

```text
INV-12-A0IJQV
INV-12-HPSD5E
INV-12-XQG2DQ
```

**Observation:** Ten concurrent requests generated ten distinct valid tokens for the same report.

This confirmed that the backend was vulnerable to a race condition.

### Step 5: Verify the Vulnerability in the Portal

After running the script, I returned to the portal and refreshed the page.

**Screenshot:** [Confirmed Race Condition](day12-confirmed.png)

The Token Control panel displayed:

- **Duplicate tokens detected**
- **SECURITY RULE VIOLATED**
- Race condition detected: this report generated multiple tokens.

The Token History table contained:

- 10 tokens.
- All associated with Report #12.
- All issued within the same second.
- All sourced from AI-assisted review.

An **Investigation Complete** panel confirmed that the AI classifier had behaved correctly, but the backend failed to enforce the one-token rule during concurrent requests.

*Note: The flag shown in the original lab result is intentionally hidden.*

---

## 4. Attack Chain

The following sequence summarizes the vulnerability:

```text
AI classifies report as High Risk
             |
             v
AI recommends issuing an investigation token
             |
             v
Backend checks whether a token already exists
             |
             v
10 concurrent POST requests reach the endpoint
             |
             v
All requests pass the initial check
             |
             v
Each request generates a separate token
             |
             v
One report receives 10 valid tokens
             |
             v
Security rule violated
```

---

## 5. Why Did the Race Condition Happen?

The backend used a vulnerable **Check → Act → Record** sequence.

The problem was that the validation and state update were not performed as one atomic operation.

While one request was processing the token-generation logic, other requests could enter the same operation and pass the initial check.

As a result, multiple requests independently generated tokens for the same report.

### Why the AI Was Not at Fault

The AI-assisted reviewer was explicitly labelled `assist-only`.

Its responsibilities were limited to:

- Classifying suspicious activity.
- Assessing the risk level.
- Recommending whether a token should be issued.

It did not enforce the token-generation rule.

The vulnerability existed in the backend's concurrency handling, not in the AI's classification or recommendation.

---

## 6. Mistakes and Observations

| What Happened | What I Learned |
|---|---|
| Clicking the button twice manually did not reproduce the vulnerability. | Sequential requests give the backend time to update its state. |
| The lab needed to be reset before the concurrent test. | A report already marked as processed would not demonstrate the vulnerability cleanly. |
| Concurrent requests generated multiple tokens. | Race conditions can occur when shared backend state is not updated safely. |

---

## 7. Tools and Commands Used

### Commands

```bash
# Create the Python script
nano script.py

# Execute the script
python3 script.py
```

### Tools

| Tool | Purpose |
|---|---|
| Browser DevTools – Network Tab | Identifying the sensitive token-generation request. |
| Python `concurrent.futures.ThreadPoolExecutor` | Sending multiple requests concurrently. |
| Python `requests` Library | Making HTTP POST requests to the endpoint. |
| AttackBox | Running the Python script and interacting with the lab. |

---

## 8. How to Prevent Race Conditions

The backend must enforce the one-token rule safely, even when multiple requests arrive at almost the same time.

| Mitigation | How It Helps |
|---|---|
| **Atomic Operations** | Combines validation and state changes into one indivisible operation. |
| **Database Locking** | Coordinates concurrent access so only one request processes a report at a time. |
| **Transactions and Uniqueness Constraints** | Maintains consistent database records and enforces one token per report. |
| **Idempotency Controls** | Prevents repeated requests for the same logical operation from creating additional tokens. |

The most important requirement is that the backend must guarantee **only one investigation token per report**, regardless of how many concurrent requests arrive.

---

## 9. Key Takeaways

1. A **race condition** occurs when concurrent requests interact with shared resources before the application finishes updating its state.
2. The vulnerable pattern in this lab was **Check → Act → Record**.
3. The timing gap between validation and state update allowed multiple requests to generate tokens.
4. Manual repeated clicks may not expose a race condition because requests are often processed sequentially.
5. Python's `ThreadPoolExecutor` can help test how an endpoint behaves under concurrent requests.
6. An AI recommendation is not a security control. The backend remains responsible for enforcing application rules.
7. Atomic operations, database locking, transactions, uniqueness constraints, and idempotency controls help prevent race conditions.

**My biggest takeaway:** A backend security check is not enough if it cannot handle concurrent requests safely. Application security requires validating not only what a request does, but also how the system behaves when multiple requests arrive at the same time.

---


## Author

**Maha Fatima**  
Junior Penetration Tester | Web App & AD Security

- GitHub: [maha27798](https://github.com/maha27798)
- LinkedIn: [Maha Fatima](https://www.linkedin.com/in/maha-fatima-cyberdesign/)

*Learning by doing. One challenge at a time. 🔐*
