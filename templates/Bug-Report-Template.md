# Bug Report Template

A reusable template for reporting defects discovered during manual testing.

## Fields

| Field | Description |
|-------|-------------|
| **Bug ID** | Unique identifier (e.g., HM-BUG-014) |
| **Summary** | Short, descriptive title of the defect |
| **Module** | Feature or component where the bug occurs |
| **Environment** | Build/version, server (e.g., Staging v2.3.1) |
| **Browser/Device** | Browser or device and OS where reproduced |
| **Severity** | Critical / Major / Minor / Trivial |
| **Priority** | High / Medium / Low |
| **Steps to Reproduce** | Numbered steps to trigger the defect |
| **Expected Result** | What should have happened |
| **Actual Result** | What actually happened |
| **Attachments/Screenshot** | Links, logs, or screenshots |
| **Status** | New / Open / In Progress / Fixed / Closed / Reopened |
| **Reported By** | Name of the reporter |
| **Date** | Date the defect was reported |

---

## Bug Report

| Field | Value |
|-------|-------|
| **Bug ID** | HM-BUG-014 |
| **Summary** | Login fails with a 500 error when password contains special characters |
| **Module** | User Authentication |
| **Environment** | Staging v2.3.1 |
| **Browser/Device** | Chrome 124 / Windows 11 |
| **Severity** | Major |
| **Priority** | High |
| **Steps to Reproduce** | 1. Navigate to the login page.<br>2. Enter a valid email.<br>3. Enter a password containing `&` or `#`.<br>4. Click **Login**. |
| **Expected Result** | User is logged in successfully, or a clear validation message is shown. |
| **Actual Result** | The page returns an HTTP 500 server error and the user is not logged in. |
| **Attachments/Screenshot** | `screenshots/HM-BUG-014.png`, console log attached |
| **Status** | Open |
| **Reported By** | SQA Engineer |
| **Date** | 2026-06-29 |
