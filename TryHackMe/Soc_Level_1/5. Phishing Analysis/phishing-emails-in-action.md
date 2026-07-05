# Phishing Emails in Action

> 🔗 **Room Source:** [TryHackMe – Phishing Emails in Action](https://tryhackme.com/room/phishingemails2rytmuv)
> 📚 **Part of:** [Phishing Analysis Module](https://tryhackme.com/module/phishing) — under the [SOC Level 1 Path](https://tryhackme.com/path/outline/soclevel1)
> ⬅️ **Prerequisite Room:** [Phishing Analysis Fundamentals](https://tryhackme.com/room/phishingemails1tryoe)
> ➡️ **Recommended Next Rooms:**
> - [Phishing Analysis Tools](https://tryhackme.com/room/phishingemails3tryoe)
> - [Phishing Prevention](https://tryhackme.com/room/phishingemails4gkxh)
> - [The Greenholt Phish](https://tryhackme.com/room/phishingemails5fgjlzxc)
> - [Snapped Phish-ing Line](https://tryhackme.com/room/snappedphishingline)

---

## Overview

This room is the applied follow-up to learning the fundamentals of phishing email analysis. Instead of theory alone, it walks through **six real-world phishing samples** that were actually used to impersonate well-known brands such as PayPal, DHL, Netflix, Apple, and Microsoft/Adobe/OneDrive.

The goal is to train your eye to catch the subtle details that separate a genuine notification from a well-crafted credential-harvesting attempt.

⚠️ **Security Warning:** The samples analyzed in this room are taken from actual phishing emails. Never interact with any IP address, domain, or attachment from these samples outside of an isolated/sandboxed environment.

---

## Why It Matters

- Most security breaches begin with a single successful phishing email.
- SOC/Security Analysts must review suspicious emails daily and make a fast, confident call: malicious or safe?
- With AI-generated content becoming common, phishing emails are getting more polished — relying only on typos to spot a scam is no longer reliable.
- Understanding how these attacks are built helps build better defenses (mail filters, staff awareness training, detection rules).

---

## Key Concepts

1. **Email Spoofing:** The display name looks trustworthy, but the actual address behind it is completely different.
2. **URL Shortening:** Hiding a link's true destination behind a shortening service to avoid raising suspicion.
3. **Tracking Pixels:** A tiny (often invisible) embedded image used to notify the attacker that the victim opened the email.
4. **Redirection Chains:** Passing the victim through several intermediate pages (impersonating OneDrive, Adobe, etc.) before landing on a fake login page.
5. **Credential Harvesting:** A fake login form that sends whatever the victim types straight to the attacker — regardless of whether the credentials are correct.
6. **Malicious Attachments:** Using PDF, Word Template (.dot), or Excel (.xlsx) files instead of direct links to bypass email filters.
7. **Hiding via BCC:** Sending the email as a Blind Carbon Copy to hide the real recipient list.
8. **Exploiting Urgency:** Phrases like "your account is suspended" or "this link expires today" push victims into acting without thinking.
9. **Payload Execution:** A link inside an Excel document attempting to download and run an executable (.exe) file on the victim's machine.

---

## Important Terms

| Term | Definition |
|--------|--------|
| Phishing | A social engineering attack designed to trick a victim into revealing sensitive data or performing a harmful action |
| Email Spoofing | Faking the sender's address or display name to appear as a trusted source |
| URL Shortening | A service that converts a long URL into a short one, often abused to hide the real destination |
| Tracking Pixel | A tiny hidden image embedded in an email that reports back to the attacker when the email is opened |
| Credential Harvesting | Creating a fake login page to steal usernames and passwords |
| BCC (Blind Carbon Copy) | A hidden copy of recipients that other recipients cannot see |
| Payload | The actual malicious code or file that carries out the attack once triggered |
| Defanging a URL | Rewriting a link into a non-clickable format (e.g., `hxxp://example[.]com`) to safely document it |
| Brand Impersonation | Copying the logos and HTML design of a known company to deceive the victim |
| .dot File | A Microsoft Word Template file extension — unusual for invoices or receipts |

---

## Process / Methodology

Steps used to analyze each suspicious email in this room:

```
1. Check the Subject Line
   → Does it create artificial urgency or an unexpected reward?

2. Check the Sender (From Address)
   → Does the display name match the actual domain behind it?

3. Check the Recipient (To/BCC)
   → Was it sent directly, or hidden via BCC?

4. Check the Email Body
   → Look for grammar issues, impersonated HTML/branding, urgency language

5. Check Links WITHOUT Clicking Them
   → Use a tool like WhereGoes to reveal the real destination
   → Watch for shortened or redirected URLs

6. Check the Raw Source / Headers
   → Look for hidden tracking pixel images
   → Verify the sender's real domain

7. Check Attachments (carefully, in an isolated environment only)
   → Is the file type unusual? (e.g., .dot instead of .docx)
   → Does it contain embedded links or executable code?

8. Document Findings (Defang every suspicious link/domain before writing it in a report)
```

---

## Real-World Examples

| Sample | Brand Impersonated | Main Technique | Attachment/Payload |
|---|---|---|---|
| Cancel Your Order | PayPal | Spoofing + shortened URL | "Cancel the order" button |
| Track Your Package | Shipping company | Tracking pixel + masked link | `Tracking.png` image |
| Download Document Here | OneDrive → Adobe → fake login | Multi-stage redirection chain | Fake login portal |
| Your Account Is on Hold | Netflix ("Netllx") | Urgency + PDF attachment | Link inside PDF |
| Your Recent Purchase | Apple Support | BCC + unusual attachment | `.dot` file |
| Scheduled Shipment | DHL Express | Geographic/language inconsistencies + payload | Excel file running `regasms.exe` |

🔗 Interactive sandbox analysis of the fourth campaign via ANY.RUN: [View Analysis](https://app.any.run/tasks/12dcbc54-be0f-4250-b6c1-94d548816e5c/)

---

## Practical Notes

- **Never click a link before verifying its true destination.** Use tools that inspect shortened URLs safely:
  🔗 [WhereGoes.com](https://wheregoes.com/)
- If your email provider (Yahoo/Gmail/Outlook) blocks images from loading automatically, it's often because it detected a potential tracking pixel.
  📖 Reference on email pixel tracking: [The Verge – Email Pixel Trackers](https://www.theverge.com/22288190/email-pixel-trackers-how-to-stop-images-automatic-download)
- Always inspect attachments inside a sandboxed environment (e.g., ANY.RUN or an isolated VM) — never on your personal machine.
- Always verify the actual file extension; some (like `.dot`) are highly unusual for invoices or receipts:
  📖 [Reference on the .dot file extension](https://www.reviversoft.com/en/file-extensions/dot)
- Understand what BCC is and how it's abused to hide recipients:
  📖 [University of Pittsburgh – BCC Explanation](https://services.pitt.edu/TDClient/33/Portal/KB/ArticleDet?ID=2057)
- When writing any security report, always **defang** links; e.g., `paypal.com` → `paypal[.]com`.
- The absence of typos does NOT mean an email is safe — AI tools have made phishing emails far more polished.

---

## Interview Notes

Common questions for SOC Analyst / Security Analyst interviews:

- **Q: How do you tell the difference between a display name and the actual sender address?**
  A: The display name is free text anyone can set, while the real "From" address in the email header determines the actual sender.

- **Q: Why do some phishing attacks use attachments instead of direct links?**
  A: To evade mail filters that scan links directly, and because certain attachments (PDF, Excel) can appear less suspicious to the average user.

- **Q: What is a tracking pixel, and why would an attacker care whether an email was opened?**
  A: It's a tiny, invisible image used to confirm that an email address is active and monitored, making it a more valuable target for future attacks.

- **Q: What's the difference between Spoofing and Phishing?**
  A: Spoofing is a technique (faking identity), while Phishing is the overall attack, which often uses spoofing as one of its tools.

---

## Exam Notes

- Always remember the distinction between:
  - **Display Name** ≠ **Actual Email Address**
- When asked for a domain/link, provide it in **defanged** format if required (`hxxps://domain[.]com`).
- BCC = **Blind Carbon Copy**.
- The attachment extension in the "Your Recent Purchase" sample is **.dot** (Microsoft Word Template), not `.docx`.
- The executable file name in the "Scheduled Shipment" sample is **regasms.exe**.
- The attack type in "Download Document Here" (fake login page) is called: **Credential Harvesting**.

---

## Mind Map

```
                      PHISHING EMAILS IN ACTION
                               |
        ---------------------------------------------------
        |             |               |                   |
   Sender Tricks   Link Tricks   Attachment Tricks    Psychological
        |             |               |                   |
  - Spoofed From   - URL Shortener  - PDF w/ link      - Urgency
  - Fake Display   - Redirect Chain - .dot file        - Fake deadline
    Name           - Tracking Pixel - .xlsx + payload  - Account hold
  - BCC hiding                        (regasms.exe)    - Brand trust
        |             |               |                   |
        -------------------------------------------------- 
                               |
                        Credential Harvesting
                         (Fake Login Portal)
                               |
                     Data Sent to Attacker Server
```

---

## Cheat Sheet

| ✅ Do | ❌ Don't |
|---|---|
| Verify the real domain behind the display name | Don't trust the display name alone |
| Use WhereGoes to inspect shortened URLs | Don't click a shortened link directly |
| Open attachments only in a sandboxed environment | Don't open unexpected attachments on your device |
| Inspect raw email headers | Don't rely on the visible layout alone |
| Watch for geographic/language inconsistencies in documents | Don't ignore small details that seem unimportant |
| Defang links when documenting findings | Don't write live/active links in reports |

---

## Key Takeaways

1. Every phishing email combines: **fake trust + urgency + hidden true destination**.
2. A display name is not proof of identity — always verify the real address.
3. Shortened URLs and tracking pixels are common tools for hiding a link's true intent.
4. Unusual attachments (like .dot) or executables hidden inside Excel files can carry malicious payloads.
5. Fake login pages steal credentials regardless of whether they're correct.
6. AI has made phishing emails far more convincing — don't rely solely on spelling errors to detect a scam.

---

## Related Topics

- [Phishing Analysis Fundamentals](https://tryhackme.com/room/phishingemails1tryoe)
- [Phishing Analysis Tools](https://tryhackme.com/room/phishingemails3tryoe)
- [Phishing Prevention](https://tryhackme.com/room/phishingemails4gkxh)
- [The Greenholt Phish](https://tryhackme.com/room/phishingemails5fgjlzxc)
- [Snapped Phish-ing Line](https://tryhackme.com/room/snappedphishingline)
- [SOC Level 1 Path](https://tryhackme.com/path/outline/soclevel1)
- Email Header Analysis
- Social Engineering Tactics
- Malware Sandboxing (ANY.RUN, Hybrid Analysis)

---

## What I Learned

Analyzing these six samples showed me that phishing isn't just "an email with a typo," as I previously assumed — it's a complete system of psychological and technical deception: starting with impersonating the sender, moving through hidden links via shortening services and redirection chains, and ending with attachments designed to slip past security filters. The biggest lesson is that **analysis should never rely on how an email looks on the surface**, but on real technical inspection (headers, raw source, actual link destinations) before making any judgment — which is exactly the mindset a SOC Analyst needs to build.
