# THM-Introduction-to-Phishing---SOC-Simulator-Challenge

**Brief**
Monitor and manage alerts using Splunk to determine if an event is a true or false positive using Splunk.

**Tools**
- TryDetectThis
- Splunk

| Event ID | Time         | Severity | Type     | Class |
| -------- | ------------ | -------- | -------- | ----- |
| 8814     | 17:27:42.027 | Medium   | Phishing | FP    |
| 8815     | 17:24:56.027 | Medium   | Phishing | TP    |
| 8816     | 17:26:10.027 | High     | Firewall | TP    |
| 8817     | 17:27:14.027 | Medium   | Phishing | TP    |
| 8818     | 17:27:42.027 | Medium   | Phishing | FP    |


==🟠**8814 Incident Classification**==
***Time of Activity:** 12/14/2026 17:27:42.027
***List of Related Entities:** j.garcia@thetrydaily.thm, 
***Reason for Classifying as False Positive:** Link attached is officially distributed by the company, deeming it safe.

==🟠**8815 Incident Classification**==
****Time of activity:**** 17:24:56.027
****List of Affected Entities:**** h.harris@thetrydaily.thm
****Reason for Classifying as True Positive:**** Email h.harris@thetrydaily.thm was targeted by a phishing email from IP []. When assessed by TryDetectThis, results for the attached link came back as malicious. 
Classic phishing techniques used like inconsistent domain, time pressure, and a link shortening tool. Attacker used these methods to try to bait user into entering PII into fake website. 
****Reason for Escalating the Alert:**** N/A
****Recommended Remediation Actions:**** Wipe the target message to prevent any users from accessing it.
****List of Attack Indicators:**** Initial action and reconnaissance

==🟠**8816 Incident Classification**==
****Time of activity:**** 17:26:10.027
****List of Affected Entities:**** 67.199.248.11:80
****Reason for Classifying as True Positive:**** Link classified as malicious upon being ran through TryDetectThis.
****Reason for Escalating the Alert:**** N/A
****Recommended Remediation Actions:**** Verify the target device was not compromised by the link and investigate its source.
****List of Attack Indicators:**** Initial access and reconnaissance

==🟠**8817 Incident Classification**==

==🟠**8818 Incident Classification**==
