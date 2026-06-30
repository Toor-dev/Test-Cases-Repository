# Handman — Exploratory Testing Charter: Login

A session-based test (SBT) charter for exploratory testing of the **Login / Authentication** flow on the Handman service marketplace. The goal is to discover usability issues, edge cases, and security risks beyond scripted test cases.

---

## Objective

Explore the login experience — credential entry, validation, error handling, session behavior, and security resilience — to evaluate **correctness, security, and usability** under varied and unexpected inputs.

## Time Box

**45 minutes** (single focused session). Extendable by one 30-minute session if high-risk findings surface.

## Environment / Setup

- Latest build on the QA/staging environment.
- Browsers: Chrome (primary), Firefox and one mobile viewport (secondary).
- A verified test account, an unverified account, and a guest (logged-out) session.

## Focus Areas

1. **Credential handling** — valid/invalid combinations, whitespace, case sensitivity of email vs password.
2. **Validation & error messaging** — generic vs specific errors (account enumeration), required-field handling.
3. **Security** — SQL-injection and XSS payloads in fields, brute-force / lockout behavior, password masking.
4. **Session behavior** — "Remember me", browser close/reopen, back button after logout, multiple tabs.
5. **Recovery flows** — forgot password, resend verification.
6. **Usability** — keyboard navigation, autofill, paste behavior, show/hide password toggle.

## Risks

- Error messages may reveal whether an email is registered (account enumeration).
- Inputs may not be sanitized, exposing SQL injection or XSS.
- Account lockout may be missing, enabling brute-force attempts.
- Session may persist after logout or be reachable via the back button.
- Password may be visible in autofill or not masked correctly.

## Test Ideas / Heuristics

- Try boundary lengths for email/password (empty, max, max+1).
- Inject `' OR '1'='1` and `<script>alert(1)</script>` into both fields.
- Rapid repeated failed logins to probe lockout / CAPTCHA.
- Log in on two tabs; log out of one and act on the other.

---

## Notes / Findings

> To be completed during the session. Capture observations, defects, questions, and follow-ups below.

| # | Observation / Finding | Severity | Repro Steps | Follow-up / Bug ID |
|---|------------------------|----------|-------------|--------------------|
| 1 | _e.g. Invalid-credentials message differs for unknown vs known email (enumeration)._ | TBD | TBD | TBD |
| 2 | | | | |
| 3 | | | | |

### Session Summary

- **Duration / actual time spent:** _TBD_
- **Areas covered vs. planned:** _TBD_
- **Bugs logged:** _TBD_
- **Coverage gaps / areas needing scripted cases:** _TBD_
- **Overall risk assessment:** _TBD_
