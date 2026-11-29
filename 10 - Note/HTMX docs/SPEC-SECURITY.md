---
title: "HTMX Server — Security Specification"
aliases: ["SPEC-SECURITY", "HTMX Security Spec"]
tags: ["backend", "nodejs", "database", "api", "documentation"]
area: "architecture"
status: "in-progress"
created: 2026-11-29
updated: 2026-11-29
---

## Authentication Flow (SPEC-SEC-001)
### Registration
- Hash password: bcrypt with 10 salt rounds
- Generate email_verification_token: crypto.randomBytes(32).toString('hex')
- Token TTL: 24 hours
- email_verified: false (default)
### Email Verification
- Find user by email_verification_token
- Check token not expired
- Set email_verified = true
- Clear email_verification_token
### Login
- Find user by email
- Check account not locked (locked_until > now)
- Check email_verified = true
- bcrypt.compare(password, password_hash)
- On password mismatch: increment failed_login_attempts
- On 5 failures: lock account for 15 minutes
- On success: create session, reset failed_attempts
### Session Management
- Express-session middleware
- Cookie settings:
  - httpOnly: true
  - secure: NODE_ENV === 'production'
  - sameSite: 'lax'
  - maxAge: 24 hours
## CSRF Protection (SPEC-SEC-003)
- Use csurf middleware
- Token injected in res.locals.csrfToken
- Required in all POST/PUT/DELETE requests
- In forms: input[name="_csrf"]
- In HTMX headers: X-CSRF-Token
## Brute Force Protection (SPEC-SEC-002)
- express-rate-limit: 5 requests per 15 minutes per IP
- Account lock: 5 failed login attempts → 15 minute lock
- Lock reset on successful login
## Password Security (SPEC-SEC-004)
- Minimum 8 characters
- At least 1 uppercase letter
- At least 1 lowercase letter
- At least 1 number
- At least 1 special character (!@#$%^&*)
## Security Headers (SPEC-SEC-005)
- Helmet configuration with CSP
- X-Frame-Options: DENY
- X-Content-Type-Options: nosniff
- Strict-Transport-Security: max-age=31536000
## XSS Prevention (SPEC-SEC-006)
- Pug auto-escapes by default
- No use of !{} for untrusted content
## SQL Injection Prevention (SPEC-SEC-007)
- Use prepared statements: db.prepare() + parameterized queries
- Never concatenate SQL strings
## Audit Logging (SPEC-SEC-008)
- Log events: registration, email_verify, login_success, login_failed, account_lock, logout
- Store: user_id, action, ip_address, user_agent, timestamp

## Note Correlate

- [[01-CORE-SPEC]] — Specifica normativa core con requisiti di sicurezza
- [[HTMX-SERVER-TDAD-SPEC-v2]] — Invarianti di sicurezza fail-closed e threat model