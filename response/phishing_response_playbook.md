# Phishing Response Playbook

## Objective

Provide a repeatable response workflow for suspicious emails reported by users or detected by security tools.

## Step 1 - Intake

- Record reporter, recipient, subject, sender, timestamp, URL, attachment, and user action.
- Preserve original email if possible.
- Defang suspicious URLs before sharing internally.

## Step 2 - Triage

- Review sender domain and display name.
- Check URL reputation and domain age.
- Review attachment type and known risky extensions.
- Determine whether the user clicked, downloaded, executed, or submitted credentials.

## Step 3 - Containment

For confirmed phishing:

- Quarantine or delete email from affected mailboxes.
- Block sender domain, URL, and file hash where appropriate.
- Disable malicious inbox rules if created.
- Revoke sessions for affected users.
- Reset credentials if credential entry is suspected.

## Step 4 - Investigation

- Search for similar emails across the organization.
- Review authentication logs for affected users.
- Check endpoint telemetry if attachment was downloaded or executed.
- Identify whether any privileged accounts were targeted.

## Step 5 - Recovery

- Confirm no suspicious mailbox forwarding rules.
- Confirm MFA status.
- Restore user access after password reset and session revocation.
- Monitor for repeated login attempts or suspicious access.

## Step 6 - Lessons Learned

- Update email filtering rules.
- Add indicators to detection tools.
- Share awareness message with affected department.
- Improve user reporting instructions.

## Escalation Criteria

Escalate to senior analyst or incident response team when:

- User submitted credentials.
- Attachment was executed.
- Privileged user is affected.
- Multiple users received the same campaign.
- Suspicious login occurs after email interaction.
