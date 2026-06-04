# Insecure Direct Object Reference (IDOR) - Summary

## Overview

Insecure Direct Object Reference (IDOR) is an access control vulnerability that occurs when an application exposes a direct reference to an internal object, such as a user ID, file name, account number, or database record, without properly checking whether the current user is authorized to access it.

IDOR is commonly linked to **horizontal privilege escalation**, where one user accesses another user's data, but it can also lead to **vertical privilege escalation**, where a normal user gains access to admin-level functionality.

---

## How IDOR Works

A typical IDOR issue happens when an application uses user-controlled input to retrieve sensitive data.

Example:

```text
https://example.com/account?id=111111
```

If a user changes the ID:

```text
https://example.com/account?id=222222
```

and the application shows another user's account data, then the application is vulnerable to IDOR.

The problem is not the existence of object IDs. The real issue is that the server does not verify whether the logged-in user is allowed to access the requested object.

---

## Common Types of IDOR

### 1. GET-Based IDOR

Occurs when attackers manipulate parameters in URLs.

Examples:

```text
/user?id=123
/user?id=124
```

Common forms include:

- Numeric ID manipulation
- Username manipulation
- File or resource path manipulation

---

### 2. POST-Based IDOR

Occurs when attackers modify form fields or request body parameters.

Example:

```json
{
  "user_id": 1001,
  "role": "user"
}
```

An attacker may change values such as `user_id`, `role`, or hidden fields to access or modify unauthorized data.

---

### 3. Cookie-Based IDOR

Occurs when attackers manipulate cookies or session-related values to impersonate another user or access restricted areas.

---

### 4. API-Based IDOR

Common in REST APIs where attackers modify endpoint parameters, headers, or object IDs.

Example:

```text
/api/users/123/orders
/api/users/124/orders
```

---

### 5. Database-Based IDOR

Occurs when database identifiers or query parameters can be manipulated to access, modify, or delete unauthorized records.

---

### 6. Session-Based IDOR

Occurs when attackers manipulate session IDs, tokens, or session variables to gain unauthorized access.

---

## How to Identify IDOR Vulnerabilities

IDOR vulnerabilities are often simple to exploit but difficult to detect automatically. Manual testing is usually required.

Useful methods include:

- Inspecting requests using browser developer tools
- Testing with tools such as Burp Suite or OWASP ZAP
- Creating two accounts and swapping object IDs between them
- Checking whether access control is enforced on the server side
- Testing URL parameters, request bodies, headers, cookies, and API endpoints

---

## Finding IDOR in Encoded IDs

Sometimes IDs are encoded using formats such as Base64.

Example workflow:

1. Find an encoded ID.
2. Decode it.
3. Modify the original value.
4. Re-encode it.
5. Send the request again.
6. Check whether unauthorized access is possible.

Base64 encoding is not encryption and can often be easily reversed.

---

## Finding IDOR in Hashed IDs

Some applications use hashed IDs instead of plain numeric values.

Example:

```text
123 -> 202cb962ac59075b964b07152d234b70
```

If the hash is predictable or based on weak algorithms such as MD5, attackers may be able to reverse or guess the original value.

---

## Finding IDOR in Unpredictable IDs

If IDs are not easily decoded or guessed, create two separate accounts and compare requests.

Test by replacing the object ID from Account A with the object ID from Account B.

If Account A can access Account B's data, the application is vulnerable.

---

## Impact of IDOR

IDOR can affect the three main areas of information security:

### Confidentiality

Attackers may access private information such as:

- Personal user data
- Financial records
- Medical information
- Internal documents
- Account details

### Integrity

Attackers may modify unauthorized data, such as:

- Changing another user's password
- Editing profile details
- Modifying orders or transactions
- Uploading false or malicious data

### Availability

Attackers may delete or disrupt resources they should not control.

Example:

```text
/delete?file=report.pdf
```

If authorization is missing, changing the filename could delete another user's file.

---

## How to Prevent IDOR

### 1. Enforce Proper Access Control

Always verify on the server side that the authenticated user has permission to access or modify the requested object.

Access control should never depend only on hidden fields, client-side checks, or obscured IDs.

---

### 2. Avoid Exposing Direct Object References

Avoid exposing sensitive internal identifiers such as:

- User IDs
- Account numbers
- Employee IDs
- Database record IDs
- File names

Use indirect references when possible.

---

### 3. Use Random Identifiers or GUIDs

Sequential IDs are easy to guess.

Weak example:

```text
/user/1001
/user/1002
```

Stronger example:

```text
/user/f492325c-ae75-4335-a2a6-1a716b723f2a
```

Random IDs do not fix broken access control, but they make enumeration harder.

---

### 4. Validate User Input

Validate user-supplied values for:

- Format
- Length
- Type
- Allowed characters
- Expected ownership

Validation should be performed on the server side.

---

## Key Takeaways

- IDOR is an access control vulnerability.
- It happens when users can access objects they do not own.
- It can appear in URLs, APIs, request bodies, cookies, headers, and sessions.
- The best defense is strong server-side authorization.
- Random IDs and GUIDs help, but they are not a replacement for access control.
- Manual testing is often required to find IDOR vulnerabilities.

---

## Useful Tools

- Burp Suite
- OWASP ZAP
- Browser Developer Tools
- Base64 Decode/Encode tools
- Hash identification and cracking tools
- Two-account manual testing

---

## References

- OWASP Access Control Guidelines
- TryHackMe IDOR Examples
- HackerOne Public Reports
- Varonis Security Articles
- Medium Security Writeups
```
