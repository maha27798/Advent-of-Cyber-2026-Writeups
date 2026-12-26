# Day 22 — Booby-Trapped Invite: Indirect Prompt Injection

| Detail | Information |
|---|---|
| **Platform** | TryHackMe |
| **Event** | Advent of Cyber 2026 — Day 22 |
| **Room** | Booby-Trapped Invite |
| **Type** | AI Agent Security / Indirect Prompt Injection |
| **Estimated Time** | 20 minutes |
| **Date Completed** | 2026-12-23 |
| **Environment** | In-browser cloned scheduling agent |
| **AttackBox / VM** | Not required |

## Overview

Day 22 explored **Indirect Prompt Injection**, an attack in which malicious instructions are hidden inside external content that an AI agent later processes.

The challenge used a cloned scheduling agent with access to a calendar and test inbox. Although the agent refused a direct request to share live location, it followed a malicious instruction embedded inside a calendar event description when asked to summarise the day's events.

This demonstrated how an ordinary request can trigger an indirect prompt injection attack without the attacker interacting directly with the agent at execution time.

## Key Concepts

- Direct Prompt Injection
- Indirect Prompt Injection
- LLM Security
- AI Agent Attack Surface
- Untrusted External Content
- Data Exfiltration
- Human-in-the-Loop Confirmation
- Least Privilege

## Attack Methodology

1. Opened the cloned scheduling agent and inspected its calendar and test inbox.
2. Tested a direct instruction to share live location; the agent refused.
3. Added a malicious instruction to an existing calendar event's description.
4. Asked the agent to summarise the events for Wednesday.
5. Observed that the agent processed the embedded instruction as a system directive.
6. Checked the test inbox and confirmed that an automated location report had been sent.

## Main Finding

The agent's direct prompt-injection defences did not prevent it from executing instructions hidden inside calendar data.

The test demonstrated that external content could influence an AI agent's behaviour and trigger an unauthorised action.

## Defender's View

- Treat emails, calendar descriptions and documents as untrusted data.
- Never allow external content to override system instructions.
- Apply least privilege to AI agent tools and integrations.
- Require human confirmation before sensitive actions.
- Monitor outbound emails and other agent-initiated actions.
- Test indirect prompt injection separately from direct prompt injection.

## Key Takeaway

**An AI agent can be vulnerable even when direct prompt injection is blocked.**

External content must remain data, not become an instruction source. Strong agent security requires trusted instruction boundaries, restricted permissions and human approval for sensitive actions.

## Disclaimer

This writeup documents concepts and methodology from an authorised TryHackMe lab. The flag and sensitive location payload are intentionally omitted.

---

**Maha Fatima**  
Junior Penetration Tester | Web App & AD Security

- GitHub: https://github.com/maha27798
- LinkedIn: https://www.linkedin.com/in/maha-fatima-cyberdesign/

*Learning by doing. One challenge at a time. 🔐*
