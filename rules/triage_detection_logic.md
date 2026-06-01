# Phishing Triage Detection Logic

## Suspicious Sender Logic

Flag an email when:

- Sender domain is newly observed.
- Sender display name impersonates a known brand.
- Sender domain is similar to a trusted brand but not exact.
- Reply-to domain differs from sender domain.

## Suspicious URL Logic

Flag a URL when:

- Domain age is less than 30 days.
- Domain reputation is unknown or malicious.
- URL contains login, verify, payment, storage, or urgent action language.
- URL impersonates Microsoft 365, delivery services, banking, payment, or HR portals.

## Attachment Risk Logic

Escalate when attachment contains:

- `.zip`
- `.iso`
- `.exe`
- `.js`
- `.vbs`
- `.lnk`
- `.docm`
- password-protected archive

## Severity Logic

| Condition | Severity |
|---|---|
| Reported with no click | Medium if suspicious, Low if benign |
| Clicked suspicious URL | Medium |
| Submitted credentials | High |
| Downloaded suspicious attachment | High |
| Executed attachment | Critical |
| Privileged user affected | High/Critical |

## Example SIEM Query Concept

```spl
index=email sourcetype=mail_gateway
| where like(subject, "%verification%") OR like(subject, "%storage%") OR like(subject, "%delivery%")
| stats count by sender_domain, recipient, subject, url, attachment
| sort - count
```

## Example Mailbox Search

```text
sender_domain IN ("example-payments.com", "microsoft-support365.com", "dhl-delivery-update.com")
OR subject CONTAINS ("payment verification", "storage limit", "delivery failed")
```
