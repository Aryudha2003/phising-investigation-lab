# Phishing Investigation & Email Triage Lab

**Author:** Deus Aryanta Prawira Yudha Lesmono  
**Role Target:** Junior SOC Analyst / Security Analyst / Cybersecurity Intern  
**Project Type:** Self-initiated cybersecurity portfolio project  
**Focus:** Phishing triage, email header review, URL analysis, user impact, incident response documentation

## Overview

This project simulates a junior SOC analyst investigation of reported suspicious emails. The goal is to review email metadata, identify phishing indicators, classify severity, and recommend response actions.

Phishing is one of the most common initial access techniques. A good entry-level security analyst should be able to review suspicious email reports, separate false positives from real threats, document evidence, and escalate when user credentials or endpoints may be at risk.

## Problem

Employees often report suspicious emails, but not every email is malicious. Security teams need a repeatable triage workflow to determine:

- Is the sender suspicious?
- Is the URL or attachment risky?
- Did the user click, download, or submit credentials?
- What response actions are required?

## Lab Scenario

A fictional company receives several suspicious email reports. One message pretends to be a payment verification request, includes a suspicious URL, and pressures the user to act quickly. The investigation reviews email metadata, URL indicators, and potential business impact.

## Repository Structure

```text
phishing-investigation-lab/
+-- README.md
+-- data/
|   +-- reported_emails.csv
|   +-- url_indicators.csv
+-- reports/
|   +-- phishing_analysis_report.md
|   +-- linkedin_post.md
+-- rules/
|   +-- triage_detection_logic.md
+-- response/
    +-- phishing_response_playbook.md
```

## Skills Demonstrated

- Phishing email triage
- Email metadata analysis
- URL and domain indicator review
- Severity classification
- User impact assessment
- Incident response documentation
- Security awareness recommendation
- MITRE ATT&CK mapping

## Key Findings

- One reported email used urgency and payment-related social engineering.
- The sender domain imitated a legitimate payment service.
- The embedded URL used a suspicious newly observed domain.
- No credential submission was confirmed in the simulated scenario.
- The recommended severity is **Medium**, with escalation if user interaction is confirmed.

## MITRE ATT&CK Mapping

| Behavior | Tactic | Technique |
|---|---|---|
| Malicious email delivery | Initial Access | Phishing |
| Suspicious link in email | Initial Access | Spearphishing Link |
| Credential collection page | Credential Access | Input Capture |
| User urgency/social engineering | Initial Access | Phishing |

## Disclaimer

This is a simulated lab project created for learning and portfolio purposes. All domains, users, and indicators are fictional or defanged.
