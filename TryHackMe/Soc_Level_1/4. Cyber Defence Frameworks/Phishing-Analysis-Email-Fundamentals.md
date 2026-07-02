# Phishing Analysis: Email Fundamentals & Investigation

## Overview

Before you can spot a malicious email, you need to understand what a *normal* email looks like under the hood — its address format, the protocols that move it across the internet, and the two blocks of data (header + body) that make it up. This note walks through that foundation and then builds on it to cover how phishing emails are constructed and how an analyst investigates them safely.

This is written as a study/reference note based on the TryHackMe "Phishing Emails: Introduction" style room, restructured and explained in my own words for quick lookup and interview prep.

---

## Why It Matters

Email is still the #1 delivery mechanism for social-engineering attacks — credential theft, malware delivery, business fraud (BEC), and initial access for larger intrusions. A SOC analyst who understands the mechanics of email delivery and structure can:

- Tell a spoofed sender from a legitimate one
- Pull real evidence (IPs, authentication results, encoded attachments) out of a raw message instead of just "eyeballing" it
- Avoid becoming a victim while investigating (defanging links/IPs, not executing attachments)
- Explain *why* something is malicious with technical proof, not just gut feeling

---

## Key Concepts

### 1. The Email Address
An email address has three parts: `username @ domain`.

- **Username** – identifies the mailbox on the server (the specific person)
- **@ symbol** – introduced by Ray Tomlinson on ARPANET in the 1970s; tells the system "route this to a domain"
- **Domain** – identifies *which* mail server is responsible for the mailbox

> Analogy: the domain is the apartment building, the username is the specific mailbox inside it. The mail server is the postal worker that uses both pieces to deliver the message.

### 2. Email Delivery Protocols
Three protocols do the heavy lifting, each with a distinct job:

| Protocol | Job |
|---|---|
| **SMTP** | Pushes/sends email from client → server → server |
| **POP3** | Downloads mail to *one* device, usually deleting it from the server afterward |
| **IMAP** | Keeps mail on the server and *syncs* it across multiple devices |

### 3. The Journey of an Email
1. Sender's client sends the message via **SMTP**
2. The sending mail server queries **DNS** for the recipient domain's mail server (MX record)
3. DNS responds with the correct mail server address
4. The message is delivered over the internet to the recipient's mail server
5. The recipient's client connects to check the mailbox
6. Mail is retrieved via **POP3** (download only) or **IMAP** (synced across devices)

![Email delivery journey](images/01-email-journey.png)

### 4. Anatomy of an Email — Two Parts
- **Header** – metadata: who sent it, who received it, the servers it passed through, timestamps, authentication results
- **Body** – the actual content, either plain text or HTML (HTML allows images, links, styling — and is what attackers abuse most)

### 5. Reading Headers From the Inbox View
The basic fields visible in almost any mail client:

| Field | Meaning |
|---|---|
| From | The claimed sender address |
| To | The recipient address |
| Reply-To | Where replies actually go (optional, often abused in phishing) |
| Subject | The subject line |
| Date | Timestamp the message was sent |

![Basic header fields as shown in an email client](images/02-email-header-fields.png)

### 6. Reading the Raw Message Source
The inbox view only shows you a *summary*. The full truth is in the raw source — every header line the message picked up as it traveled, plus the raw body.

In Thunderbird: **View → Message Source** (shortcut `Ctrl+U`).

![Opening Message Source in Thunderbird](images/03-view-message-source.png)

The raw source exposes details the normal view hides, such as:
- `Received:` lines (shows every hop/server the message passed through, including the **originating IP address**)
- `DKIM-Signature` (cryptographic proof of the sending domain)
- Full `Subject`, `From`, `To`, `Sender`, `Reply-To`, and `Date` fields exactly as sent

![Raw header details including originating IP](images/04-raw-header-details.png)

### 7. Email Body: Text vs HTML
Plain text emails are simple and low-risk to render. HTML emails can embed logos, buttons, tracking pixels, and disguised links — which is exactly why phishing emails are almost always HTML-formatted (they need to *look* legitimate).

![Text-based email vs HTML-formatted phishing email](images/05-text-vs-html-email.png)

### 8. Inspecting HTML Source
Mail clients often block remote images by default (a built-in phishing protection). Viewing the raw HTML source reveals what the rendered view hides — real link destinations, tracking/click-redirect URLs, and embedded image sources.

![Rendered HTML view next to its raw HTML source](images/06-rendered-vs-raw-html.png)

Notice in a real raw HTML sample how a displayed phone number or button actually wraps a completely different tracking/redirect link (`ant.anki-tech.com/ga/click/...` pointing through to another domain) — this mismatch between *what's shown* and *where it goes* is a core phishing indicator.

### 9. Reconstructing Attachments From Source
Attachments are embedded directly in the raw message as encoded text. Key header lines to look for:

| Header | Purpose |
|---|---|
| `Content-Type` | The file type, e.g. `application/pdf` |
| `Content-Disposition` | Confirms it's an attachment + gives the filename |
| `Content-Transfer-Encoding` | Usually `base64` — how the binary file is represented as text |

The block of base64 text underneath **is** the file. Decode it (CyberChef's "From Base64" recipe, or an online base64→PDF converter) to reconstruct and safely inspect the original attachment in an isolated environment.

![Attachment shown as base64 inside the raw email source](images/07-attachment-base64.png)

---

## Process / Methodology

**Standard email investigation workflow:**

1. **Check the visible header** — From, To, Reply-To, Subject, Date. Does the Reply-To differ from From? Red flag.
2. **Open the raw message source** (`Ctrl+U` in Thunderbird, or "Show Original" in Gmail).
3. **Extract the originating IP** from the top-most `Received:` line.
4. **Check authentication results** — look for `Authentication-Results:` and note which server performed SPF/DKIM/DMARC checks and whether they passed.
5. **Inspect the HTML body source** — look at real `href=` destinations vs. the displayed text.
6. **Identify and reconstruct attachments** — check `Content-Type`, `Content-Disposition`, decode `base64` blobs in an isolated tool (never open directly on a host machine).
7. **Defang everything** before writing it into a report or ticket.
8. **Classify the email** — spam, phishing, spear phishing, whaling, smishing, vishing, or BEC.

---

## Real-World Examples

### Example 1 — Spoofed Brand Domain (ADT Security Services phishing)
A newsletter-style email claims to be from **ADT Security Services** but is actually sent from a look-alike domain:

- **From:** `ADT Security Services <newsletters@ant.anki-tech.com>`
- **Reply-To:** `reply@ant.anki-tech.com`
- **Subject:** "Help protect your budget by protecting your home"

The domain `ant.anki-tech.com` has nothing to do with ADT — it's a spoofed/impersonating sender designed to borrow ADT's trust. Every link and image in the HTML body routes through this same suspicious domain (`ant.anki-tech.com/ga/click/...`), confirming this is a phishing/malspam campaign rather than a real ADT communication.

### Example 2 — Fake "Netflix" Payment Attachment
An email styled to look like a Netflix billing notice includes a "Payment-updated.pdf" attachment. Inspecting the raw source shows:
- `Content-Type: application/pdf; name="Payment-updated.pdf"`
- `Content-Disposition: attachment; filename="Payment-updated.pdf"`
- `Content-Transfer-Encoding: base64`

Decoding the base64 blob reconstructs the actual PDF for safe, isolated analysis (this is where a hidden "flag" or malicious payload would be found in a lab exercise).

### Example 3 — Fake "Trusted Sender" / Cloud Storage Scam
A more advanced example impersonates a "Cloud Storage-Team" and is even flagged by the mail provider as **"sent by Trusted Sender"** — but inspecting the popup detail reveals the real sender:

- **From:** `Cloud Storage-Team <asvmrns@mrjomiop.mlpoydgzeg.nexiqmarket.biz>`
- **Mailed-by / Signed-by:** `mlpoydgzeg.nexiqmarket.biz`

This uses classic urgency ("Last Notice: Your account will be locked within 48 hours") and a fake reward ("Receive 50 GB") to drive a panicked click. The random subdomain gibberish (`mrjomiop.mlpoydgzeg.nexiqmarket.biz`) is a strong giveaway of a disposable phishing infrastructure domain, despite the "Trusted Sender" label (which typically just means SPF/DKIM passed for *that* domain — not that the domain is legitimate).

![Fake "Trusted Sender" cloud storage phishing example](images/08-spoofed-sender-example.png)

---

## Practical Notes

- **"Trusted Sender" / passing DKIM ≠ safe.** It only proves the message wasn't spoofed *from that exact domain* — the domain itself can still be an attacker-owned throwaway domain.
- Always **defang** URLs, domains, and IPs before pasting them into chat, tickets, or documentation:
  - `http://www.suspiciousdomain.com` → `hxxp[://]www[.]suspiciousdomain[.]com`
  - CyberChef recipes: [Defang URL](https://gchq.github.io/CyberChef/#recipe=Defang_URL(true,true,true,'Valid%20domains%20and%20full%20URLs')) / [Defang IP Addresses](https://gchq.github.io/CyberChef/#recipe=Defang_IP_Addresses())
- Never decode/open a suspected malicious attachment on your host machine — use CyberChef, a VM, or a sandbox.
- Blocked remote images in your mail client (Thunderbird does this by default) is a built-in defense — don't manually override it during investigation.
- Reply-To ≠ From is one of the fastest tells of a phishing setup, since replies are silently redirected to an attacker-controlled inbox.

---

## Interview Notes

Likely interview questions and how to answer them concisely:

- **"Walk me through how you'd investigate a suspicious email."**
  → Check header fields → view raw source → extract originating IP and auth results → inspect HTML body source for real link destinations → check/decode attachments → defang IOCs → classify and report.

- **"What's the difference between phishing, spear phishing, and whaling?"**
  → Phishing = broad/generic, targets anyone. Spear phishing = targeted with personalized info. Whaling = spear phishing aimed specifically at executives (CEO/CFO).

- **"How do you safely handle a malicious attachment during analysis?"**
  → Never open it directly; extract and decode the base64 in an isolated tool like CyberChef, or detonate in a sandboxed VM.

- **"What's SPF/DKIM/DMARC and why do they matter here?"**
  → They're email authentication mechanisms that verify a sending domain is authorized to send that mail and that content wasn't tampered with in transit; results appear in the `Authentication-Results` header and help distinguish spoofed vs. legitimate senders.

- **"What is BEC?"**
  → Business Email Compromise — an attacker gains access to a *real, legitimate* internal mailbox and uses it (not a spoof) to trick employees into fraudulent transfers or actions.

---

## Exam Notes

- Know the **3-part structure** of an email address (username, @, domain).
- Memorize protocol roles: **SMTP = send**, **POP3 = download to one device**, **IMAP = sync across devices**.
- Know the **6-step email journey** (client → SMTP → DNS lookup → delivery → recipient checks mailbox → POP3/IMAP retrieval).
- Header fields to recognize on sight: From, To, Reply-To, Subject, Date.
- Know that raw source reveals: originating IP, DKIM-Signature, full header chain, and body HTML/attachments.
- Attachment reconstruction requires 3 headers: `Content-Type`, `Content-Disposition`, `Content-Transfer-Encoding` (base64).
- Know all 6 malicious-email categories: Spam, Phishing, Spear Phishing, Whaling, Smishing, Vishing — plus BEC as a related but distinct attack type.
- Know how to defang a URL/IP by hand if asked in a written exam.

---

## Mind Map

```
                          EMAIL FUNDAMENTALS
                                 |
        -------------------------------------------------
        |                       |                        |
   EMAIL ADDRESS           DELIVERY                  STRUCTURE
   username@domain      SMTP / POP3 / IMAP         Header + Body
        |                       |                        |
   @ = routes to           6-step journey:          Header: From, To,
   domain's server     client->SMTP->DNS->deliver    Reply-To, Subject,
                        ->recipient->POP3/IMAP        Date, Received,
                                                       Auth-Results
                                                            |
                                                      Body: Text or HTML
                                                            |
                                                   Attachments = base64
                                                   inside Content-Type /
                                                   Content-Disposition

                          PHISHING ANALYSIS
                                 |
        -------------------------------------------------
        |                       |                        |
   TYPES                  RED FLAGS                  SAFE ANALYSIS
  Spam / Phishing      Spoofed sender             Defang URLs/IPs
  Spear Phishing       Urgency wording             View raw source
  Whaling               Brand mimicry              Decode in CyberChef
  Smishing              Generic greeting           Never open directly
  Vishing               Hidden/shortened links
  (+ BEC = compromised  Malicious attachments
   real account)
```

---

## Cheat Sheet

| Task | How |
|---|---|
| View raw message source (Thunderbird) | `View → Message Source` or `Ctrl+U` |
| Find originating IP | Top-most `Received:` line in raw source |
| Check sender authenticity | Look at `Authentication-Results:` header |
| Spot Reply-To mismatch | Compare `From:` vs `Reply-To:` |
| Find real link destination | View HTML source, check actual `href=` value |
| Identify an attachment | Look for `Content-Type`, `Content-Disposition`, `Content-Transfer-Encoding` |
| Decode a base64 attachment | [CyberChef – From Base64](https://gchq.github.io/CyberChef/#recipe=From_Base64('A-Za-z0-9%2B/%3D',true,false)) or [Base64→PDF converter](https://www.apivoid.com/tools/base64-to-pdf/) |
| Defang a URL | [CyberChef – Defang URL](https://gchq.github.io/CyberChef/#recipe=Defang_URL(true,true,true,'Valid%20domains%20and%20full%20URLs')) |
| Defang an IP | [CyberChef – Defang IP Addresses](https://gchq.github.io/CyberChef/#recipe=Defang_IP_Addresses()) |

---

## Key Takeaways

1. Email structure (address, protocols, header/body) is the foundation every phishing investigation is built on.
2. The inbox view is a *summary* — the raw message source is the ground truth.
3. HTML bodies routinely disguise real link destinations behind legitimate-looking text or buttons.
4. Attachments are just base64 text blocks inside the message — they can be decoded and inspected safely without opening them directly.
5. "Trusted Sender" / passing authentication checks does not mean the domain is legitimate — it only proves the message came from where it claims to.
6. Always defang indicators before sharing them to avoid accidental clicks.
7. BEC is a distinct, higher-risk category because it abuses a *real* compromised account rather than a spoofed one.

---

## Related Topics

- SPF, DKIM, and DMARC email authentication
- URL/IP reputation lookup (VirusTotal, AbuseIPDB)
- Malware sandboxing (Any.Run, Joe Sandbox, Cuckoo)
- CyberChef recipes for encoding/decoding and defanging
- MITRE ATT&CK — Initial Access: Phishing (T1566)
- TryHackMe SOC Level 1 Path → Phishing Analysis module:
  - [Phishing Emails in Action](https://tryhackme.com/room/phishingemails2rytmuv)
  - [Phishing Analysis Tools](https://tryhackme.com/room/phishingemails3tryoe)
  - [Phishing Prevention](https://tryhackme.com/room/phishingemails4gkxh)
  - [The Greenholt Phish](https://tryhackme.com/room/phishingemails5fgjlzxc)
  - [Snapped Phish-ing Line](https://tryhackme.com/room/snappedphishingline)

---

## What I Learned

Working through this material reinforced that phishing detection isn't guesswork — it's evidence-based. The biggest shift in mindset was learning to *stop trusting the rendered view* of an email entirely and always drop into the raw source, because that's where spoofing, redirect chains, and hidden attachments actually reveal themselves. I also picked up the habit of defanging indicators automatically, and a much clearer mental model of why IMAP/POP3/SMTP each exist rather than just memorizing acronyms. The attachment-reconstruction workflow (spotting `Content-Type` / `Content-Disposition` / base64 and decoding it) is a skill I can now apply directly in real SOC ticket triage.

> **Note on lab-specific answers:** A few TryHackMe room questions (exact `X-Originating-IP` values, the decoded PDF flag, and the specific `Authentication-Results` mail server for `email3.eml`) are unique per-VM instance/session and are best confirmed by running through the raw source in your own deployed machine using the methodology above, rather than copying a static answer.
