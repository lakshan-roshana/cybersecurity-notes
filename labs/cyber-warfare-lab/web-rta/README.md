# Cyber Warfare Labs – Web-RTA

## Lab Overview

Platform: Cyber Warfare Labs
Training: Web-RTA
Application: WebApp 01 and WebApp 02
Focus: Web application security
Tools: Kali Linux, Burp Suite, ffuf, Firefox
Status: Completed with reference-assisted learning

## 1. Objectives

Understand and investigate common web application vulnerabilities, including:

- XML External Entity (XXE)
- Server-Side Request Forgery (SSRF)
- JSON Web Tokens (JWT)
- OAuth authentication
- One-Time Password (OTP) authentication

## 2. XXE – Local File Disclosure

### What is XXE?

XML External Entity (XXE) is a vulnerability that occurs when an XML parser processes external entity references without appropriate restrictions.

### Vulnerability identification

During XML event submission, I investigated whether the application processed external XML entities.

### Test payload

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE event [
  <!ENTITY xxe SYSTEM "file:///etc/passwd">
]>
<event>
  <title>&xxe;</title>
  <description>Test event</description>
  <happening_at>2051-12-31 10:00</happening_at>
  <visibility>user</visibility>
</event>
```
### Observation

The application returned the contents of `/etc/passwd` in the event title.

### Impact

An attacker could potentially read sensitive local files accessible to the application process.

### Key learning

- XML external entities
- Local file disclosure
- XML parser security
- Linux filesystem basics

### What is SSRF?

SSRF occurs when an application makes server-side requests to resources specified or influenced by a user.

### Investigation

- Investigated internal resource access.
- Examined the application's request-handling functionality.
- Studied the security implications of accessing internal services.

### Key learning

- Internal service exposure
- Localhost and internal network addressing
- Server-side request validation

## 4. Authentication and Authorization

### JWT

Studied JWT structure and examined:

- Header
- Payload
- Signature
- Subject (`sub`)
- Role claims

### OAuth

Investigated the authorization flow, client identification and requested scopes.

### OTP

Studied OTP validation, HTTP request methods, session handling and authentication responses.


