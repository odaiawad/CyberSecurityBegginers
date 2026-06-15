# Web Application Security — Fundamentals & Common Vulnerabilities

> **Certifications Covered:** eJPT · PNPT · CPTS · OSCP · CompTIA Security+ · University Studies
> **Source Room:** TryHackMe — Web Application Security
> **Difficulty:** Beginner
> **Tags:** `web-security` `OWASP` `IDOR` `broken-access-control` `injection` `authentication`

---

## Overview

Web applications are software programs accessed through a browser — no installation required. They run on remote servers and interact with databases to serve dynamic content to users. Because they handle sensitive data (credentials, financial records, personal information), they are a primary target for attackers. Understanding how web apps work under the hood is the first step to securing or testing them.

---

## Learning Objectives

By the end of this module, you should be able to:

- Explain what a web application is and how it communicates with backend systems
- Identify the OWASP Top 10 vulnerability categories relevant to web apps
- Describe how Identification & Authentication Failures, Broken Access Control, Injection, and Cryptographic Failures work
- Demonstrate a basic IDOR attack manually by manipulating URL parameters
- Understand the attacker's perspective during each stage of a web interaction (login → search → payment)

---

## Core Concepts

### How Web Applications Work

A web application follows a **client-server model**:

1. The **client** (browser) sends a request to a remote **server**
2. The server processes the request, often querying one or more **databases**
3. The server returns a **response** (HTML, JSON, etc.) that the browser renders

**Example — Online Shopping Search Flow:**

```
User types "laptop" → Browser sends request → Web App queries Products DB
→ DB returns results → Web App formats HTML → Browser displays results
```

The user only sees the polished front end. The entire backend infrastructure — databases, business logic, authentication systems — is invisible to them but fully accessible to an attacker who knows where to look.

### What Is a Database?

A database is an organized data store. A typical e-commerce platform uses multiple databases:

| Database | What It Stores |
|---|---|
| Products DB | Names, images, specs, prices |
| Customers DB | Names, addresses, emails, phone numbers |
| Sales DB | Purchase history, payment records |

Compromising a single database can expose an entire organization's sensitive data.

### Bug Bounty Programs

Many companies (Google, Microsoft, Facebook) pay researchers to find and responsibly disclose vulnerabilities — from a few hundred to tens of thousands of USD depending on severity. Understanding web app security opens doors to legitimate, paid security research.

---

## Important Terminology

| Term | Definition | Why It Matters |
|---|---|---|
| Web Application | A program accessed via a browser, running on a remote server | The primary target of modern attacks |
| Server | A computer running continuously to serve client requests | Hosts the web app and its logic |
| Database | Organized storage for data (products, users, transactions) | Theft of a DB is one of the most damaging attacks |
| Identification | Establishing *who* a user is (username) | First factor in access control |
| Authentication | Proving the user *is* who they claim to be (password/MFA) | Weak auth leads to account takeover |
| Authorization / Access Control | What an authenticated user is *allowed* to do | Broken access control exposes other users' data |
| Brute Force | Automated trial of many passwords to find valid credentials | Exploits weak/no rate-limiting on login pages |
| Encryption | Transforming plaintext into unreadable ciphertext | Protects data in transit and at rest |
| Ciphertext | The scrambled output of encryption | Useless to an attacker without the key |
| Injection | Inserting malicious code into user input fields | Can cause DB leakage, RCE, and more |
| IDOR | Insecure Direct Object Reference — accessing resources by guessing IDs | A subset of Broken Access Control |
| OWASP Top 10 | A ranked list of the most critical web application security risks | Industry-standard reference for web security |
| Bug Bounty | A program where companies pay researchers to find vulnerabilities | Legal and profitable avenue for security skills |
| HTTP vs HTTPS | HTTP is plaintext; HTTPS is encrypted with TLS | Sending credentials over HTTP exposes them to interception |

---

## Methodology

### Attacker's Perspective at Each Stage of a Web Interaction

```
Stage 1: Login Page
  └─ Try brute force (automated password guessing)
  └─ Test for weak lockout policies (unlimited attempts?)
  └─ Check if passwords are sent in cleartext (HTTP?)

Stage 2: Search / Input Fields
  └─ Inject special characters to test for SQL Injection
  └─ Attempt to retrieve data the app shouldn't return
  └─ Try to trigger unintended code execution

Stage 3: Payment / Data Submission
  └─ Inspect whether data is sent over HTTP (cleartext)
  └─ Check for weak encryption algorithms
  └─ Test for default or weak cryptographic keys
```

---

## OWASP Top 10 Vulnerabilities Covered

### 1. Identification and Authentication Failure

**Definition:** Weaknesses in how users are identified and their identity verified.

**How It Works:**
- No rate limiting on login → attacker runs automated brute-force
- Weak password policy → users choose easily-guessed passwords
- Passwords stored as plaintext → if the DB is stolen, all passwords are immediately exposed

**Why It's Dangerous:** Full account takeover, privilege escalation, mass credential theft.

**Common Causes:**
- No account lockout or CAPTCHA
- No multi-factor authentication (MFA)
- Insecure password hashing (MD5, SHA1 without salt)

**Detection Methods:**
- Test login with unlimited attempts — does the app slow down or block?
- Attempt login with known weak passwords (`admin`, `password123`)
- Review how password reset flows work

**Mitigation:**
- Implement rate limiting and account lockout
- Enforce strong password policies
- Hash passwords with `bcrypt`, `argon2`, or `scrypt`
- Require MFA for sensitive accounts

**Exam Note:** If a login page allows unlimited attempts → **Identification and Authentication Failure**

---

### 2. Broken Access Control

**Definition:** Users can perform actions or access data beyond their intended permissions.

**How It Works:**
- Violating the **Principle of Least Privilege** — users get more access than needed
- Manipulating object IDs in URLs to access other users' data (→ IDOR)
- Accessing authenticated-only pages without logging in

**Why It's Dangerous:** One customer viewing another's bank transactions, modifying prices, accessing admin panels.

**Common Causes:**
- Access checks done on the client side (easily bypassed)
- Sequential, predictable resource IDs
- Missing server-side authorization checks

**Detection Methods:**
- Change URL parameters (e.g., `?id=16` → `?id=17`) and observe if data changes
- Try accessing authenticated pages while logged out
- Test lower-privileged accounts against higher-privileged endpoints

**Mitigation:**
- Enforce access control server-side, never client-side
- Use unpredictable IDs (UUIDs instead of sequential integers)
- Validate that the requesting user owns the requested resource

**Real-World Example (IDOR):**
```
Legitimate URL:  https://shop.example.com/customers/user?id=16
Attacker tries: https://shop.example.com/customers/user?id=17
Result:          Attacker views another user's account data
```

**Exam Note:** IDOR is a **subcategory** of Broken Access Control.

---

### 3. Injection

**Definition:** User-supplied input is processed as executable code by the application or its backend.

**How It Works:**
The application fails to properly validate or sanitize user input. The attacker embeds special characters or commands that the server interprets and executes.

**Most Common Types:**
- **SQL Injection** — malicious SQL statements in a search or login field
- **Command Injection** — OS commands embedded in input
- **XSS (Cross-Site Scripting)** — malicious JavaScript injected into pages viewed by other users

**Why It's Dangerous:** Complete database extraction, server compromise, user session hijacking.

**Common Causes:**
- No input validation
- No use of parameterized queries / prepared statements
- Trusting user input without sanitization

**Mitigation:**
- Use parameterized queries / prepared statements for all DB interactions
- Validate and sanitize all user input (whitelist over blacklist)
- Apply Web Application Firewalls (WAF) as a secondary layer

---

### 4. Cryptographic Failures

**Definition:** Sensitive data is exposed due to missing, weak, or incorrectly implemented encryption.

**How It Works:**

| Failure | Example | Risk |
|---|---|---|
| No encryption in transit | Sending credentials over HTTP | Anyone on the network can read them |
| Weak algorithm | Caesar cipher, MD5 | Trivially broken by modern tools |
| Weak/default key | Using `1234` as encryption key | Key is guessable |

**Why It's Dangerous:** Exposed passwords, payment card numbers, PII, session tokens.

**Common Causes:**
- Using HTTP instead of HTTPS
- Using deprecated algorithms (DES, MD5, SHA1)
- Hardcoding encryption keys or using defaults

**Mitigation:**
- Enforce HTTPS everywhere (TLS 1.2+)
- Use modern, vetted cryptographic algorithms (AES-256, SHA-256+)
- Manage keys securely (never hardcode, rotate regularly)

**Exam Note:** Cleartext credentials over the network → **Cryptographic Failures**

---

## Tools Used

### Browser Developer Tools

**Purpose:** Inspect HTTP requests/responses, URL parameters, cookies, and headers without any additional software.

**How to Use:**
- Open with `F12` or right-click → Inspect
- Navigate to the **Network** tab to see all requests
- Look at request URLs, query parameters, and response bodies

**Practical Notes:**
- Check if sensitive data (passwords, tokens) appears in plaintext in requests
- Modify cookies or URL parameters directly to test IDOR

---

### Burp Suite (Community Edition)

**Purpose:** Intercept, inspect, and modify HTTP/HTTPS traffic between browser and server.

**Key Features for This Module:**
- **Proxy** — intercept requests before they reach the server
- **Repeater** — resend modified requests and compare responses
- **Intruder** — automate parameter fuzzing (e.g., brute-forcing IDs)

**Example Use Case (IDOR Testing):**
```
1. Intercept request: GET /customers/user?id=16
2. Send to Repeater
3. Change id=16 to id=17, id=18, id=15...
4. Observe if different user data is returned
```

---

## Enumeration Notes

When assessing a web application, enumerate the following before exploiting:

- **Entry Points:** Login pages, search fields, contact forms, file uploads, URL parameters
- **Authentication Mechanisms:** Password policies, MFA, lockout behavior
- **Object References:** Sequential IDs in URLs, filenames, or API responses
- **Data Transmission:** Is the site on HTTP or HTTPS? Are cookies marked `Secure` and `HttpOnly`?
- **Error Messages:** Verbose errors can reveal backend technology (database type, framework)

---

## Practical IDOR Walkthrough

**Scenario:** An inventory management system has IDOR in its user activity endpoint.

**Steps:**
1. Log in as your own user account
2. Navigate to "Your Activity" — observe the URL structure (e.g., `?user_id=5`)
3. Manually change the `user_id` parameter to other values (1, 2, 3...)
4. If the server returns another user's activity without checking permissions → **IDOR confirmed**
5. Review the activity of other users to identify who made unauthorized changes
6. Use the same vulnerability to revert the malicious changes

**Key Insight:** The server is trusting the client-supplied `user_id` value without verifying that the requesting user actually owns that ID. Server-side validation is completely absent.

---

## Defensive Perspective

| Attack | Defense |
|---|---|
| Brute Force Login | Rate limiting, CAPTCHA, account lockout, MFA |
| IDOR | Server-side ownership checks, unpredictable UUIDs |
| Injection | Input validation, parameterized queries, WAF |
| Cleartext Transmission | Enforce HTTPS, HSTS headers |
| Weak Passwords | Strong password policy, bcrypt hashing, MFA |
| Broken Access Control | Principle of Least Privilege, server-side authorization |

---

## Interview Questions

**Q1: What is the difference between authentication and authorization?**
> Authentication verifies *who you are* (proving identity via credentials). Authorization determines *what you can do* (permissions granted after authentication). Both can be vulnerable independently.

**Q2: What is an IDOR vulnerability and how do you test for it?**
> IDOR (Insecure Direct Object Reference) occurs when an application exposes internal object references (like sequential IDs) without validating that the requester has permission to access that object. You test it by changing ID values in URLs, request bodies, or cookies and observing whether unauthorized data is returned.

**Q3: Why is storing passwords in plaintext dangerous?**
> If the database is breached, every user's password is immediately exposed. Even with a breach, properly hashed passwords (bcrypt, argon2) require significant computational effort to crack, buying time and limiting damage.

**Q4: What is the difference between HTTP and HTTPS?**
> HTTP transmits data in plaintext — anyone performing a man-in-the-middle attack can read it. HTTPS encrypts traffic with TLS, ensuring confidentiality and integrity between client and server.

**Q5: What does the Principle of Least Privilege mean in web security?**
> Every user, service, or process should only have the minimum access required to perform its function. Granting excessive permissions means a compromised account causes disproportionate damage.

**Q6: What OWASP category does IDOR belong to?**
> IDOR is a subcategory of **Broken Access Control** — the #1 category in the OWASP Top 10.

**Q7: What is a brute-force attack and how is it mitigated?**
> Brute force involves systematically trying many password combinations using automated tools. Mitigations include account lockouts, rate limiting, CAPTCHA, and MFA.

**Q8: What makes a cryptographic algorithm "weak"?**
> Weak algorithms are those that can be broken in a reasonable time with modern hardware — for example, MD5, SHA1, DES, or simple ciphers like Caesar cipher. A strong algorithm is computationally infeasible to break without the key.

**Q9: What is SQL Injection and why is it dangerous?**
> SQL Injection inserts malicious SQL code into user input fields. If the app doesn't sanitize input, the injected code executes against the database — potentially dumping all data, bypassing authentication, or deleting records.

**Q10: How does a bug bounty program benefit both companies and researchers?**
> Companies receive vulnerability reports from skilled researchers before malicious actors exploit them, reducing breach risk. Researchers are rewarded financially for their skills and practice ethical, legal security research.

---

## Exam Notes

| Scenario | Vulnerability Category |
|---|---|
| Login allows unlimited attempts | Identification and Authentication Failure |
| Username/password sent over HTTP (cleartext) | Cryptographic Failure |
| Changing `?id=5` to `?id=6` reveals another user's data | Broken Access Control (IDOR) |
| Search field returns DB data when given `'` or `--` | Injection |
| Password file contains unhashed plaintext passwords | Identification and Authentication Failure |
| App uses HTTP instead of HTTPS | Cryptographic Failure |
| Marketing employee can access finance documents | Broken Access Control |

---

## Mind Map

```
                      WEB APPLICATION SECURITY
                              │
          ┌───────────────────┼────────────────────┐
          │                   │                    │
    HOW APPS WORK       OWASP TOP 10          IDOR ATTACK
          │                   │                    │
    ┌─────┴─────┐    ┌────────┼────────┐    ┌─────┴──────┐
  Client     Server  │        │        │  Predict   No Auth
  (Browser)  (DB)   Auth   Access   Crypto   ID      Check
                   Failure Control  Failure  Numbers     │
                     │       │        │              Change ?id=
                  Brute   IDOR    Cleartext        in URL
                  Force   Weak    HTTP vs
                  Weak    IDs     HTTPS
                  Pwd
```

---

## Cheat Sheet

```bash
# Manual IDOR Test — change user ID in URL
https://target.com/user?id=5   →   try id=1,2,3,4,6,7...

# Check if site uses HTTP (insecure)
curl -I http://target.com | grep "HTTP/"

# Look for sequential file patterns
IMG_1003.JPG  →  try IMG_1001.JPG, IMG_1002.JPG, IMG_1004.JPG

# OWASP Top 10 Quick Reference
A01 - Broken Access Control      ← IDOR lives here
A02 - Cryptographic Failures     ← HTTP, weak keys, MD5
A03 - Injection                  ← SQLi, XSS, CMDi
A07 - Identification & Auth Fail ← Brute force, weak passwords

# Strong Password Hashing (Dev Reference)
bcrypt / argon2 / scrypt   ← GOOD
MD5 / SHA1 (unsalted)      ← BAD (never use for passwords)

# HTTPS Enforcement (Server Config)
Strict-Transport-Security: max-age=31536000; includeSubDomains
```

---

## Common Beginner Mistakes

- **Confusing Authentication with Authorization** — auth confirms identity; authz grants permissions. Both must be tested separately.
- **Assuming HTTPS means the app is secure** — HTTPS only protects data in transit, not the application logic itself.
- **Thinking IDOR only works with numbers** — IDOR can use filenames, UUIDs, usernames, or any predictable reference.
- **Ignoring error messages** — verbose errors are a goldmine of information about backend technology.
- **Testing only the login page** — every input field, URL parameter, and API endpoint is a potential attack surface.

---

## Key Takeaways

- Web applications are programs running on remote servers, connecting to databases — and every layer can be vulnerable.
- The OWASP Top 10 provides a practical taxonomy of the most impactful web vulnerabilities.
- **IDOR** is one of the simplest yet most impactful vulnerabilities — just changing a number in a URL can expose thousands of user records.
- Broken Access Control is currently the **#1 ranked** OWASP vulnerability category.
- Cryptographic failures are often invisible to the end user but devastating when exploited.
- Most vulnerabilities stem from **trusting user input** without proper validation, authorization checks, or secure coding practices.

---

## Related Topics

- SQL Injection (A03)
- Cross-Site Scripting / XSS (A03)
- File Inclusion Vulnerabilities (LFI/RFI)
- HTTP Methods and REST API Security
- OWASP Top 10 (Full List)
- Burp Suite Fundamentals
- Session Management and Cookie Security
- TLS/SSL Fundamentals
- Authentication Bypass Techniques

---

## What I Learned

1. **Web apps are layered systems** — understanding the client → server → database flow is essential before attacking or defending any of them.

2. **Access control is the biggest failure point** — IDOR is beginner-accessible but represents a real-world critical vulnerability. Simply changing `?id=16` to `?id=17` can expose another person's entire account.

3. **Cryptography is easy to get wrong** — using HTTP, choosing MD5 for hashing, or hardcoding keys are all common mistakes developers still make.

4. **The attacker follows the user journey** — from login to search to payment, each user interaction is an attack surface. Thinking like a user *and* an attacker simultaneously is a core penetration testing skill.

5. **OWASP Top 10 is a framework, not just a list** — these categories represent patterns of failure, not individual bugs. Recognizing the pattern in any system is more valuable than memorizing names.

6. **Manual testing is foundational** — before reaching for automated tools, understanding how to manually manipulate URLs, parameters, and inputs reveals how the application *thinks* about trust.
