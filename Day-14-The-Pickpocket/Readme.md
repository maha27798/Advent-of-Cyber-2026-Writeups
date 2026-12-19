# Day 14 — The Pickpocket: Info Stealer Malware Awareness

| | |
|---|---|
| **Platform** | TryHackMe |
| **Event** | Advent of Cyber 2026 — Day 14 |
| **Room** | The Pickpocket: Info Stealer Malware Awareness |
| **Type** | Malware Awareness / Hands-on Lab |
| **Date Completed** | 15 December 2026 |
| **Tags** | `malware` `info-stealer` `password-manager` `MFA` `security-awareness` `aoc2026` |

> **Disclaimer:** This write-up covers the concepts and methodology demonstrated in the lab. The flag is intentionally redacted in accordance with TryHackMe rules.

---

## 1. Overview

In this challenge, McSkidy discovers a suspicious program on a recovered machine. The program had been stealing saved browser passwords from residents across Wareville, allowing the GET Bandits to access their accounts.

The room focuses on understanding **info stealer malware**, how it obtains browser-stored credentials, and how everyday security practices can help prevent credential theft.

### Learning Objectives

1. Understand malware and common misconceptions about it.
2. Recognise different types of malware.
3. Understand how info stealers obtain browser-saved passwords.
4. Learn how password managers and MFA improve account security.
5. Observe a safe demonstration of an info stealer and a password-manager defence.

**Lab setup:** One hands-on lab machine.

---

## 2. Task 2 — What Is Malware?

Malware means **malicious software**. It is software designed to harm a person, computer, or information, often without the user's knowledge.

Unlike legitimate software, malware works against the user's interests. Some malware is designed to remain hidden while collecting information.

### Common Malware Myths

| Myth | Reality |
|---|---|
| I'd know if my computer was infected. | Malware can operate silently while the computer appears normal. |
| Malware only comes from suspicious websites. | Downloads, email attachments, and malicious advertisements can also distribute malware. |
| Antivirus makes me completely safe. | Antivirus is one layer of protection, not a guarantee. |
| Only large companies are targeted. | Individuals are also targeted because their accounts and personal information are valuable. |

### Main Types of Malware

| Type | Description | Analogy |
|---|---|---|
| **Virus** | Attaches itself to a file or program and spreads when executed. | A cold that spreads through contact. |
| **Worm** | Spreads independently across networks. | A weed spreading on its own. |
| **Trojan** | Pretends to be legitimate software to trick users into running it. | A gift box containing something harmful. |
| **Ransomware** | Locks or encrypts files and demands payment. | A burglar changing the locks. |
| **Spyware / Info Stealer** | Secretly monitors activity or steals information. | A pickpocket stealing without being noticed. |
| **Adware** | Displays unwanted advertisements and may track activity. | Unwanted junk mail. |

The malware discussed in this room is an **info stealer**.

---

## 3. Task 3 — There's No Such Thing as Free Software

### How Does an Info Stealer Get onto a Computer?

An info stealer needs to be executed before it can steal information. Attackers commonly trick users into running it through:

- Cracked versions of paid software and games.
- Fake download websites.
- Malicious advertisements and search results.
- Unexpected email attachments and links.

**Key lesson:** Be cautious when downloading software that is normally paid but offered for free through unofficial sources.

### Why Are Browser-Saved Passwords a Target?

Browsers store saved passwords in an encrypted form. However, the decryption key is also available on the same computer because the browser needs it to autofill credentials.

A program running under the logged-in user's account may be able to access the browser's stored credentials and use the same decryption mechanism.

This means the attacker may not need to crack or guess the passwords.

### Why Is a Password Manager Different?

A password manager protects credentials inside a vault secured by a master password.

In this lab's demonstration:

- The vault file could be copied.
- The vault remained locked.
- The master password was not stored on the machine.
- The demonstration tool could not access the vault's contents.

---

## 4. Hands-on Lab — Watching the Info Stealer Work

> **Safety note:** The lab uses fictional Wareville credentials and a safe demonstration tool. It does not access real browser accounts.

### Step 1 — Locate the Recovered Tool

```bash
cd ~/recovered-tool
ls
```

**Observation:** Two files were available:

- `peek-passwords.sh`
- `peek-passwords.py`

These files act as a safe stand-in for an info stealer.

### Step 2 — Run the Demonstration Tool

```bash
./peek-passwords.sh
```

![Terminal output showing browser logins and a locked password-manager vault](day14-stealer-output.png)

**Observation:** The tool displayed saved browser credentials in plain text.

| Website | Username | Password |
|---|---|---|
| `mail.wareville.thm` | `holly.evergreen` | `Winter2024!` |
| `bank.wareville.thm` | `e.scrooge` | `M0neyB4gs$` |
| `shop.wareville.thm` | `b.baubles` | **[REDACTED — LAB FLAG]** |
| `forum.wareville.thm` | `echo` | `h0hoho2024` |

**Result:** The demonstration showed how quickly an info stealer can retrieve credentials stored by a browser.

### Step 3 — Test the Password Manager Defence

```bash
./peek-passwords.sh --target vault
```

**Output:**

```text
Trying to steal from the password-manager vault: /home/ubuntu/vault/vanfreezy.kdbx
The vault is LOCKED.
It needs a master password that is NOT stored on this machine.
Nothing was stolen.
```

**Observation:** The tool located the password-manager vault but could not open it because the master password was not stored on the machine.

**Result:** The same demonstration tool that retrieved browser credentials could not retrieve the contents of the locked vault.

---

## 5. Browser Passwords vs Password Manager

| Comparison | Browser Password Store | Password Manager Vault |
|---|---|---|
| Encrypted data location | On the machine | On the machine |
| Unlock mechanism in this lab | Available on the same machine | Master password required |
| What the demonstration tool could do | Retrieve saved credentials | Copy the vault but not open it |
| Lab result | Credentials exposed | Vault remained locked |

---

## 6. Security Practices to Prevent Info Stealer Attacks

### 1. Use a Password Manager

- Store passwords in a dedicated password manager.
- Use a strong master password.
- Generate unique passwords for different accounts.
- Remove previously saved browser passwords after migrating them.

**Important limitation:** Malware already running as the user may sometimes capture a master password when it is entered. A password manager is an important defence, not complete protection against every type of malware.

### 2. Enable Multi-Factor Authentication (MFA)

MFA adds another verification step beyond a password.

Examples include:

- Authentication app codes.
- Phone approval prompts.
- Physical security keys.

Even if an attacker obtains a password, another authentication factor may prevent access.

**Important limitation:** Sophisticated info stealers may also target active login sessions. MFA should therefore be combined with other security practices.

### 3. Download Software Carefully

- Download software from official websites.
- Prefer trusted app stores.
- Avoid cracked or unofficial software.
- Be cautious with unexpected attachments and download links.
- Verify download sources before executing files.

---

## 7. Attack vs Defence Chain

### Attack Scenario

```text
Cracked or fake software downloaded
              |
              v
User executes the malicious program
              |
              v
Info stealer runs under the logged-in user
              |
              v
Accesses browser password storage
              |
              v
Retrieves saved credentials
              |
              v
Credentials can be used to access victim accounts
```

### Password Manager Defence

```text
User stores credentials in a password manager
              |
              v
Info stealer locates the vault file
              |
              v
Vault remains protected by its master password
              |
              v
Demonstration tool cannot unlock the vault
              |
              v
Nothing is stolen in this lab scenario
```

---

## 8. Mistakes and Lessons Learned

| Initial Expectation | What I Learned |
|---|---|
| I expected the attack to require an exploit or a complicated technique. | The demonstrated attack was simple because the browser's credential data and unlocking mechanism were available on the same machine. |

---

## 9. Tools Used

| Tool | Purpose |
|---|---|
| `peek-passwords.sh` | Safe demonstration of browser credential theft. |
| `peek-passwords.py` | Helper script used by the demonstration tool. |
| Linux Terminal | Executing the lab commands and observing results. |

---

## 10. Defender's Perspective

From a defensive security perspective, this lab highlights several important practices:

- Avoid using the browser as the only storage location for passwords.
- Use a dedicated password manager and protect its vault.
- Enable MFA, especially for email, banking, and account-recovery services.
- Download software only from trusted and official sources.
- Treat unexpected attachments and suspicious links carefully.
- Use antivirus and endpoint protection as layers of defence.
- Monitor unusual processes and suspicious access to browser credential stores.

---

## 11. Key Takeaways

- Malware is software designed to work against the user.
- Info stealers silently collect sensitive information.
- Browser-saved passwords can become a valuable target.
- A password manager can protect credentials behind a separate master password.
- MFA adds another layer of account protection.
- Unofficial downloads and cracked software can expose users to malware.
- Combining password managers, MFA, and safe download habits provides stronger protection.

**My biggest lesson:** Sometimes an attacker does not need to break a complicated system. They only need to exploit a security weakness that users overlook.

---



### Screenshot Reference

| Screenshot | Description |
|---|---|
| `day14-stealer-output.png` | Demonstration output showing browser credentials and the locked vault. |

---

## Author

**Maha Fatima**  
Junior Penetration Tester | Web App & AD Security

- **GitHub:** https://github.com/maha27798
- **LinkedIn:** https://www.linkedin.com/in/maha-fatima-cyberdesign/

*Learning by doing. One challenge at a time. 🔐*
