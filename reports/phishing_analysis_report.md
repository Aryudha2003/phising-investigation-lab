# Phishing Analysis Report

## Executive Summary

This lab reviews five simulated reported emails and classifies them based on sender trust, URL reputation, attachment risk, user action, and likely business impact.

The highest-risk cases are:

- **PHISH-005:** Delivery-themed email with ZIP attachment and malicious URL.
- **PHISH-003:** Microsoft 365 impersonation with suspicious credential-harvest URL.
- **PHISH-001:** Payment verification lure using a newly observed suspicious domain.

## Triage Method

Each email was reviewed using the following workflow:

1. Identify sender domain and display-name mismatch.
2. Review subject line for urgency or business process abuse.
3. Check URL reputation, domain age, and brand impersonation.
4. Review attachment type and likely execution risk.
5. Confirm user action: reported, opened, clicked, downloaded, or submitted credentials.
6. Assign severity and recommend response actions.

## Case Review

### PHISH-001 - Invoice Payment Verification

**Indicators**

- Sender display name: `Payment Security Team`
- Sender email: `billing-security@example-payments.com`
- URL: `hxxps://secure-payment-review[.]com/verify`
- Domain age: 3 days
- User action: reported, no click

**Assessment**

The email uses payment-related urgency and a newly observed domain. The domain appears designed to look like a payment review portal. Since the user reported the email without clicking, confirmed impact is limited.

**Severity:** Medium  
**Verdict:** Suspicious phishing attempt  
**Recommended actions:** Block URL, quarantine similar emails, notify finance users, monitor for clicks.

### PHISH-003 - Microsoft 365 Storage Limit

**Indicators**

- Sender email: `security-alert@microsoft-support365.com`
- URL: `hxxps://m365-storage-check[.]com/login`
- User action: clicked link
- Brand impersonation: Microsoft 365

**Assessment**

The email impersonates Microsoft 365 and uses a credential-harvest style URL. Because the user clicked the link, the incident should be escalated to confirm whether credentials were entered.

**Severity:** High if credentials submitted, Medium otherwise  
**Verdict:** Credential phishing attempt  
**Recommended actions:** Interview user, check sign-in logs, reset password if needed, revoke sessions, enforce MFA.

### PHISH-005 - DHL Delivery Failed

**Indicators**

- Sender email: `tracking@dhl-delivery-update.com`
- Attachment: `shipping_label.zip`
- URL reputation: malicious
- User action: downloaded attachment

**Assessment**

The case contains both a suspicious URL and compressed attachment. Since the attachment was downloaded, endpoint review is required.

**Severity:** High  
**Verdict:** Malicious phishing email  
**Recommended actions:** Isolate endpoint if executed, collect EDR telemetry, block indicators, remove email from mailboxes.

## Severity Matrix

| Case | Verdict | Severity | Reason |
|---|---|---|---|
| PHISH-001 | Suspicious | Medium | Payment lure with new domain, no click |
| PHISH-002 | Benign | Low | Internal HR portal |
| PHISH-003 | Suspicious | Medium/High | Microsoft 365 impersonation, clicked link |
| PHISH-004 | Likely benign | Low | Legitimate GitHub URL |
| PHISH-005 | Malicious | High | ZIP attachment downloaded, malicious URL |

## Recommended Controls

- Add URL indicators to blocklist.
- Search mail gateway for similar sender domains and subjects.
- Remove malicious messages from user mailboxes.
- Review authentication logs for affected users.
- Enforce MFA and conditional access.
- Train users to report suspicious payment, delivery, and mailbox storage emails.
- Create a phishing triage playbook for SOC L1 analysts.

## Analyst Notes

This project demonstrates that phishing triage is not only about detecting bad links. A complete investigation considers user action, business context, attachment type, domain reputation, and identity risk after interaction.
