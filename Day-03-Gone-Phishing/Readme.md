# Day 03 — Gone Phishing

**TryHackMe Advent of Cyber 2026**

> Everyone in Wareville received the same email. McSkidy was the exception. This room explores how phishing manipulates people and how to identify suspicious emails before interacting with them.

## Room Overview

| Detail | Information |
|---|---|
| Room | Gone Phishing |
| Event | Advent of Cyber 2026 — Day 3 |
| Duration | 30 minutes |
| Status | Completed — 100% |
| Main Topic | Phishing Awareness |
| Focus | Social Engineering and Email Analysis |

## Learning Objectives

- Understand phishing and social engineering.
- Learn why phishing attacks manipulate human behaviour.
- Identify common email red flags.
- Inspect sender addresses and lookalike domains.
- Preview links before opening them.
- Verify unexpected requests through a second channel.
- Distinguish legitimate emails from phishing attempts.

## Key Concepts

### 1. Phishing and Social Engineering

Phishing is a form of social engineering in which attackers manipulate people into clicking malicious links, sharing credentials, or performing actions that benefit the attacker.

### 2. Psychological Triggers

The Wareville phishing email used three persuasion techniques:

- **Authority:** Pretending to represent an employer or trusted organisation.
- **Tempting Offer:** Offering an attractive benefit, such as paid leave.
- **Urgency:** Pressuring recipients to act quickly.

### 3. Five Email Red Flags

| Red Flag | What to Check |
|---|---|
| Display Name | Verify the actual sender address. |
| Lookalike Domain | Check for swapped, missing, or added characters. |
| Masked Link | Preview the real destination before clicking. |
| Urgency | Be cautious of pressure to act immediately. |
| Generic Greeting | Look for impersonal greetings such as "Dear Customer". |

### 4. Safe Link Verification

- Hover over links on desktop to preview their destination.
- Long-press links on mobile to inspect the URL.
- Compare the actual domain with the expected organisation.
- Confirm unexpected requests through a trusted second channel.

## Practical Exercise — The Verdict

The room provided an interactive Wareville inbox containing different emails.

For each email, the investigation involved:

1. Expanding the sender details.
2. Checking the actual sender address.
3. Previewing the destination URL.
4. Reviewing the greeting, offer, and urgency.
5. Deciding whether the email was legitimate or phishing.

The inbox provided feedback after each decision and revealed a completion flag after the pass threshold was reached.

*The flag value is intentionally not included in this writeup.*

## Security Takeaways

- Phishing targets human judgement rather than directly exploiting software vulnerabilities.
- A familiar display name does not guarantee a trustworthy sender.
- Lookalike domains can deceive recipients.
- A legitimate-looking message can still contain a malicious link.
- Good grammar and professional formatting do not prove authenticity.
- Unexpected requests should be verified independently.
- Report suspicious emails instead of interacting with them.

## Recommended Further Learning

- [Phishing Basics](https://tryhackme.com/room/phishingbasics)
- [Phishing Analysis Fundamentals](https://tryhackme.com/room/phishingemails1tryoe)
- [Phishing Emails in Action](https://tryhackme.com/room/phishingemails2rytmuv)



## Author

**Maha Fatima**  
Junior Penetration Tester | Web App & AD Security

- GitHub: https://github.com/maha27798
- LinkedIn: https://www.linkedin.com/in/maha-fatima-cyberdesign/

*Learning by doing. One challenge at a time. 🔐*
