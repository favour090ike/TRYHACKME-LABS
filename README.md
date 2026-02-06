# TryHackMe Labs & SOC Portfolio
Welcome to my cybersecurity portfolio. This repository documents my hands-on experience with security monitoring, incident response, and threat analysis through various TryHackMe rooms and labs.

##  Project Overview
The goal of this repository is to demonstrate my ability to:
* Analyze security alerts in a SOC environment.
* Identify True Positives vs. False Positives.
* Document incident findings and remediation steps.
* Utilize tools like Splunk, Wireshark, and various EDR platforms.

---

##  Lab: SOC Process - Phishing Analysis (Alert 8814)

# Incident Summary
On February 6th, 2026, an alert was triggered for an inbound email containing a suspicious external link.

 **Alert ID: 8814
**Category: Phishing
 **Severity: Medium

# Investigation Details
 **Victim:** j.garcia@thetrydaily.thm
 **Attacker Entry Point:** A spoofed HR onboarding email from `onboarding@hrconnex.thm`.
 **Artifacts Identified:** Suspicious URL link designed to harvest credentials or deliver malware.

### Resolution
This alert was classified as a **True Positive**. My response included:
1. **Reporting:** Detailed the time of activity and affected entities.
2. **Analysis:** Identified social engineering tactics used in the subject line "Action Required."
3. **Remediation:** Recommended blocking the sender domain and blacklisting the malicious URL.

---

## 🚀 Skills Demonstrated
 **Incident Triage:** Prioritizing alerts based on severity and impact.
 **Technical Writing:** Creating clear, concise case reports for stakeholders.
 **Threat Identification:** Recognizing Indicators of Compromise (IoCs) like malicious URLs and sender domains.
