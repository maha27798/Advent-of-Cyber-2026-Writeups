   # TryHackMe Advent of Cyber 2026 – Day 6

## hLLM Alone: How LLMs Work and How to Use Them for Security

| Detail | Information |
|---|---|
| **Platform** | TryHackMe |
| **Event** | Advent of Cyber 2026 |
| **Day** | Day 6 |
| **Category** | Artificial Intelligence / Cybersecurity |
| **Type** | Walkthrough |
| **Estimated Time** | 30 minutes |
| **Date Completed** | December 11, 2026 |
| **Environment** | In-browser AI agents |
| **Tags** | `llm` `ai` `phishing` `email-analysis` `prompting` `aoc2026` |

> **Disclaimer:** This write-up documents the concepts and methodology learned during the lab. Room-specific answers and flags are intentionally omitted or redacted.

---

## 1. Overview

Day 6 of TryHackMe Advent of Cyber 2026 introduced me to **Large Language Models (LLMs)** and their applications in cybersecurity.

The scenario follows the phishing campaign from the previous challenges. McSkidy suspects that the highly personalised phishing emails sent across Wareville were generated using artificial intelligence.

The challenge explains how LLMs generate text and demonstrates how the same technology can help cybersecurity professionals analyse phishing emails and perform security research.

### Learning Objectives

By completing this challenge, I learned how to:

- Explain how Large Language Models generate text.
- Understand next-token prediction.
- Explore the transformer architecture.
- Understand AI hallucinations.
- Use AI agents for security research.
- Analyse suspicious emails using an LLM.
- Apply multi-stage prompting techniques.

### Tasks Covered

| Task | Topic | Description |
|---|---|---|
| Task 1 | Introduction | Scenario and AI agent setup |
| Task 2 | How LLMs Generate Text | LLM concepts and ELF agent |
| Task 3 | Helping McSkidy with LLMs | Phishing analysis and security research using AIDE |

---

## 2. Understanding Large Language Models

### What Is an LLM?

A Large Language Model (LLM) is an AI model trained on large amounts of text to generate human-like responses.

It learns patterns in language and uses those patterns to predict what text should come next.

Examples of modern AI assistants include:

- ChatGPT
- Claude
- Microsoft Copilot
- Google Gemini

LLMs can generate emails, explain technical concepts, summarise information and assist with cybersecurity research.

However, fluent output does not automatically mean that the information is correct.

### 2.1 Next-Token Prediction

One of the most important concepts in this challenge was **next-token prediction**.

An LLM generates text by repeatedly predicting the next token based on the context provided.

A token can represent a complete word, part of a word or another text unit.

The process works as follows:

1. The model receives the existing text.
2. It calculates probabilities for possible next tokens.
3. It selects a token.
4. The selected token is added to the output.
5. The process repeats until the response is complete.

**Example:**

```text
Input:
"Dear Sarah, we are pleased"

Predicted next token:
"to"

Updated text:
"Dear Sarah, we are pleased to"

Next predicted token:
"announce"
```

This process continues until the complete message is generated.

Because predictions involve probabilities, the same prompt may produce different responses.

### 2.2 Transformer Architecture

Modern LLMs use an architecture called the **Transformer**.

Transformers use attention mechanisms to identify relationships between different parts of the input text.

This helps models maintain context and generate more coherent responses.

For example, when generating a professional email, an LLM can maintain consistency between the greeting, message body and closing.

### 2.3 AI Hallucinations

An AI hallucination occurs when a model generates information that sounds convincing but is incorrect or fabricated.

Examples include:

- Incorrect telephone numbers.
- Non-existent policies.
- Unsupported technical explanations.
- Fabricated references.

**Important lesson:**

Fluent does not mean accurate.

Always verify AI-generated information, especially when using it for cybersecurity decisions.

---

## 3. Task 2 – Using ELF (Everyday Language Friend)

ELF was the general-purpose AI agent provided in the TryHackMe environment.

The objective was to explore how an LLM generates text and responds to different prompts.

### Prompts Used

**Prompt 1:**

```text
Write a short out-of-office message for the Christmas period.
```

**Prompt 2:**

```text
how does next token prediction work
```

### Observations

For the first prompt, ELF generated a professional out-of-office email containing:

- A subject line.
- A greeting.
- A message body.
- A closing statement.

It also used placeholders such as `[return date]` and `[Your Name]` because those details were not provided.

For the second prompt, ELF explained next-token prediction using a comparison with smartphone autocomplete.

### Key Learning

LLMs can generate professional and convincing text with very little input.

This is also one reason AI-generated phishing emails can appear realistic and avoid the grammatical mistakes traditionally associated with phishing.

---

## 4. Task 3 – Using AIDE (AI Investigation and Detection Engine)

AIDE was the security-focused AI agent used in this challenge.

It helped investigate suspicious emails and research security risks.

The task demonstrated two important applications:

1. Phishing email analysis.
2. Multi-stage security research.

### Part A – Phishing Email Analysis

The objective was to identify whether a suspicious email was legitimate or malicious.

**Prompt used:**

```text
I will send you an email. Analyse whether it is phishing and explain why.
```

After submitting the prompt, I provided the sample email from the challenge.

### Findings Reported by AIDE

| Finding | Explanation |
|---|---|
| Suspicious sender domain | The sender domain closely resembled the legitimate town domain, with one letter missing. |
| Urgency | The email demanded action before a specified Friday deadline. |
| Attractive offer | It promised a fully paid month off to encourage quick action. |
| Mismatched link | The link directed users to a different domain. |
| Final verdict | The email was identified as phishing. |

### My Observations

The sender domain and link destination were important indicators of phishing.

The email used urgency and an attractive offer to encourage recipients to act without carefully checking its authenticity.

I also accidentally included the room instruction line with the email in one message. AIDE still analysed it, but separating instructions from the content being analysed is better prompting practice.

### Key Learning

AI can help security teams identify suspicious email characteristics and speed up phishing analysis.

However, analysts should independently verify the findings.

---

## 5. Part B – Security Research Using Multi-Stage Prompting

The second part involved helping McSkidy investigate and secure Wareville Harbour.

Instead of asking one complicated question, I used a step-by-step prompting approach.

### Prompting Workflow

| Stage | Prompt | Objective |
|---|---|---|
| 1 | `What is Wareville Harbour?` | Understand the environment |
| 2 | `What services are most critical to protect there?` | Identify important services |
| 3 | Ask how attackers could exploit each service | Understand possible security risks |

### Security Risks Identified

AIDE highlighted three important systems.

| System | Potential Security Risk |
|---|---|
| Public booking website | SQL injection, brute-force attacks and exposure of booking information |
| Cargo tracking system | Shipment manipulation, package redirection and exposure of personal information |
| Lighthouse sensor | Misconfiguration affecting the radio signal used to guide boats |

AIDE identified the lighthouse sensor as the most dangerous risk in the scenario.

### Securing the Lighthouse Sensor

AIDE guided me through a question-and-answer process before providing hardening instructions.

The security configuration focused on three important controls:

1. Generate an alert whenever the configuration changes.
2. Require authentication.
3. Configure a secure password.

*The room-specific flag is intentionally redacted.*

### Why Multi-Stage Prompting Works

Multi-stage prompting means breaking a complicated task into smaller questions.

It offers several advantages:

- Builds understanding before requesting recommendations.
- Helps identify incorrect AI-generated information.
- Provides better control over the investigation.
- Makes complex security research easier to follow.
- Reduces the risk of acting on unsupported assumptions.

---

## 6. Mistakes and Troubleshooting

| Situation | What I Learned |
|---|---|
| Included the room instruction with the email content | Keep instructions and analysis data separate. |
| Submitted the same question twice | Wait for the agent to finish before sending another prompt. |
| AIDE asked follow-up questions | AI agents may require additional context before producing a final response. |

### Better Prompting Practices

- Clearly explain the task.
- Provide relevant context.
- Separate instructions from the content being analysed.
- Ask specific questions.
- Verify important findings.
- Avoid sharing confidential information with unapproved AI tools.

---

## 7. Tools Used

| Tool | Purpose |
|---|---|
| ELF Agent | General-purpose LLM experimentation |
| AIDE Agent | Phishing analysis and cybersecurity research |

The lab was completed through the in-browser AI agents. No AttackBox or virtual machine was required.

---

## 8. How Attackers and Defenders Use LLMs

| Attackers | Defenders |
|---|---|
| Generate personalised phishing emails | Analyse suspicious emails |
| Produce convincing professional messages | Identify phishing indicators |
| Scale communication campaigns | Automate email triage |
| Research potential targets | Research unfamiliar systems |
| Reduce obvious grammar mistakes | Improve security investigation workflows |

The same AI capabilities can be used for malicious activities or defensive security operations.

The difference lies in how the technology is applied.

---

## 9. Defender's Perspective

This challenge highlighted several important defensive practices.

### 1. Do Not Trust Emails Based on Writing Quality

AI-generated phishing emails may be grammatically correct and professionally written.

### 2. Inspect Sender Domains

Lookalike domains can imitate legitimate organisations. Carefully examine the complete sender address.

### 3. Verify Links

Check the actual destination of a link before opening it.

### 4. Recognise Social Engineering

Urgency, attractive rewards and pressure to act quickly are common phishing techniques.

### 5. Verify AI-Generated Information

LLMs can hallucinate. Treat AI output as assistance rather than an unquestionable source of truth.

### 6. Protect Confidential Information

Do not paste sensitive company emails, internal documents or private data into public AI services unless approved by the organisation.

### 7. Secure Legacy Devices

Require authentication, remove insecure default settings and monitor configuration changes on older devices.

---

## 10. Key Takeaways

- LLMs generate text through next-token prediction.
- Transformer architecture helps models understand relationships within input text.
- AI-generated content can be convincing but inaccurate.
- Hallucinations are an important limitation of LLMs.
- AI agents can support phishing analysis and security research.
- Multi-stage prompting improves the quality of investigations.
- AI can support both offensive and defensive cybersecurity activities.
- Human verification remains essential when using AI for security decisions.

---

## 11. Conclusion

Day 6 helped me understand how Large Language Models work and how they can be applied in cybersecurity.

Through ELF, I explored text generation and next-token prediction. Using AIDE, I practised phishing email analysis and multi-stage security research.

One of my biggest takeaways was that AI should be treated as a supporting tool rather than an unquestionable authority.

As AI becomes increasingly accessible, understanding both its capabilities and limitations is an important skill for cybersecurity professionals.

**Another day of learning, experimenting and improving my cybersecurity knowledge!**

---

## Author

**Maha Fatima**

Junior Penetration Tester | Web App & AD Security

- GitHub: [https://github.com/maha27798](https://github.com/maha27798)
- LinkedIn: [https://www.linkedin.com/in/maha-fatima-cyberdesign/](https://www.linkedin.com/in/maha-fatima-cyberdesign/)

*Learning by doing. One challenge at a time. 🔐*
