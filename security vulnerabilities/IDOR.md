# Insecure Direct Object Reference (IDOR)

## Overview

Insecure Direct Object Reference (IDOR) is an access control vulnerability that occurs when an application exposes a direct reference to an internal object, such as a user ID, file name, account number, or database record, without properly checking whether the current user is authorized to access it.

IDOR is commonly related to horizontal privilege escalation, where one user accesses another user's data. It can also lead to vertical privilege escalation, where a normal user gains access to admin-level functionality.

---

## How IDOR Works

A typical IDOR vulnerability happens when an application uses user-controlled input to access sensitive data.

Example:

```text
https://example.com/account?id=111111
```

If a user changes the ID:

```text
https://example.com/account?id=222222
```

and the application displays another user's account information, then the application is vulnerable to IDOR.

The issue is not the existence of object IDs. The real problem is that the server does not verify whether the logged-in user is allowed to access the requested object.

---

## Common Types of IDOR

### 1. GET-Based IDOR

GET-based IDOR occurs when attackers manipulate parameters in URLs.

Example:

```text
https://example.com/user?id=123
https://example.com/user?id=124
```

Common examples include:

- Numeric ID manipulation
- Username manipulation
- File path manipulation
- Resource identifier manipulation

---

### 2. POST-Based IDOR

POST-based IDOR occurs when attackers modify form fields or request body parameters.

Example:

```json
{
  "user_id": 1001,
  "role": "user"
}
```

An attacker may change values such as `user_id`, `role`, or hidden form fields to access or modify unauthorized data.

---

### 3. Cookie-Based IDOR

Cookie-based IDOR occurs when attackers manipulate cookies or session-related values to impersonate another user or access restricted areas.

Examples include modifying:

- User IDs
- Session tokens
- Roles
- Privilege values

---

### 4. API-Based IDOR

API-based IDOR is common in REST APIs where attackers manipulate endpoint parameters, headers, or object IDs.

Example:

```text
/api/users/123/orders
/api/users/124/orders
```

If the server does not verify ownership, an attacker may access another user's data.

---

### 5. Database-Based IDOR

Database-based IDOR happens when attackers manipulate database identifiers or query parameters to access, modify, or delete records they are not authorized to manage.

---

### 6. Session-Based IDOR

Session-based IDOR occurs when attackers manipulate session IDs, tokens, or session variables to gain unauthorized access or privileges within an application.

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

Sometimes applications encode IDs using formats such as Base64.

Example process:

1. Find an encoded ID.
2. Decode it.
3. Modify the original value.
4. Re-encode it.
5. Send the request again.
6. Check whether unauthorized access is possible.

Base64 encoding is not encryption. It can usually be decoded easily.

---

## Finding IDOR in Hashed IDs

Some applications use hashed IDs instead of plain numeric values.

Example:

```text
123 -> 202cb962ac59075b964b07152d234b70
```

If the hash is predictable or based on weak algorithms such as MD5, attackers may be able to guess or reverse the original value.

---

## Finding IDOR in Unpredictable IDs

If IDs are not easy to decode or guess, create two different accounts and compare their requests.

Testing method:

1. Create Account A.
2. Create Account B.
3. Capture a request from Account A.
4. Replace Account A's object ID with Account B's object ID.
5. Send the request again.

If Account A can access Account B's data, the application is vulnerable to IDOR.

---

## Impact of IDOR

IDOR can affect confidentiality, integrity, and availability.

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

If authorization is missing, changing the filename could allow an attacker to delete another user's file.

---

## How to Prevent IDOR

### 1. Enforce Proper Access Control

Always verify on the server side that the authenticated user has permission to access or modify the requested object.

Access control should not depend only on:

- Hidden fields
- Client-side checks
- Obscured IDs
- Frontend restrictions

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

Random IDs and GUIDs make enumeration harder, but they do not replace proper access control.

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
- Hash identification tools
- Two-account manual testing

---

## Source

This summary is based on the following article:

[All About Insecure Direct Object Reference (IDOR)](https://medium.com/@insightfulrohit/all-about-insecure-direct-object-reference-idor-666cad6a94f0)

---

## References

- [Original Medium Article](https://medium.com/@insightfulrohit/all-about-insecure-direct-object-reference-idor-666cad6a94f0)
- OWASP Access Control Guidelines
- TryHackMe IDOR Examples
- HackerOne Public Reports
- Varonis Security Articles
```
