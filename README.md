# THM-Introduction-to-Phishing---SOC-Simulator-Challenge

**Brief**
Monitor and manage alerts using Splunk to determine if an event is a true or false positive and document your findings accurately for upper management.

**Tools**  
TryDetectThis  
Splunk

| Event ID | Time         | Severity | Type     | Class |
| -------- | ------------ | -------- | -------- | ----- |
| 8814     | 17:27:42.027 | Medium   | Phishing | FP    |
| 8815     | 17:24:56.027 | Medium   | Phishing | TP    |
| 8816     | 17:26:10.027 | High     | Firewall | TP    |
| 8817     | 17:27:14.027 | Medium   | Phishing | TP    |


==🟠**8814 Incident Classification**==  
****Time of Activity:**** 12/17/2026 16:52:51.516  
****List of Related Entities:****
- j.garcia@thetrydaily.thm
- onboarding@hrconnex.thm
- https://hrconnex.thm/onboarding/15400654060/j.garcia
- win-3452  
****Reason for Classifying as False Positive:**** 12/17/2026 16:52:51.516 user j.garcia@thetrydaily.thm was reached out to by onboarding@hrconnex.thm regarding on boarding but the embedded link was flagged for suspicious activity--ultimately blocking the email. Upon further inspection, I found out that the HR department tried getting ahold of IT to see why their message wouldn't go through, confirming this to be a real email address and link.


==🟠**8815 Incident Classification**==  
****Time of activity:**** 12/17/2026 16:56:04.516  
****List of Affected Entities:****  
- Dest address: h.harris@thetrydaily.thm  
- Dest IP: 67.199.248.11:80  
- win-3457  

****Reason for Classifying as True Positive:**** At 12/17/2026 16:56:04.516, email address urgents@amazon.biz (10.20.2.17:34257) targets user h.harris@thetrydaily.thm (67.199.248.11:80) with a spear phishing email claiming to be Amazon and creating a sense of urgency to get Harris to click on the malicious link (http://bit.ly/3sHkX3da12340). Upon further inspection on Splunk, it is shown that Harrison was the only one to receive said email, but unfortunately also clicked on the link. Results followed up on event ID 8816

****Reason for Escalating the Alert:**** N/A  
****Recommended Remediation Actions:**** N/A  
****List of Attack Indicators:****  
- Source address: urgents@amazon.biz  
- Source IP: 10.20.2.17:34257  
- link: http://bit.ly/3sHkX3da12340  


==🟠**8816 Incident Classification**==  
****Time of activity:**** 12/17/2026 16:57:18.516  
****List of Affected Entities:****  
- Dest IP: 10.20.2.17:34257 (h.harris@thetrydaily.thm)  
- win-3457  
****Reason for Classifying as True Positive:**** At 12/17/2026 16:57:18.516 Hannah Harris (67.199.248.11) opens the link sent to her via email by the IP address 10.20.2.17. Upon clicking, it is seen that the action is blocked due to the firewall rule "Blocked Websites."  

****Reason for Escalating the Alert:**** N/A  
****Recommended Remediation Actions:**** Could be a possible training on the dangers of phishing emails.  
****List of Attack Indicators:****  
- URL: http://bit.ly/3sHkX3da12340  
- Source IP: 67.199.248.11:80  


==🟠**8817 Incident Classification**==  
****Time of activity:**** 12/17/2026 16:58:22.516  
****List of Affected Entities:****  
- Receiver: c.allen@thetrydaily.thm  
- User: Charlotte Allen  
- Recipient IP: 10.20.2.25  
- win-3463    
****Reason for Classifying as True Positive:**** At 12/17/2026 16:58:22.516 an email from no-reply@m1crosoftsupport.co was received by c.allen@thetrydaily.thm claiming to be Microsoft. This email had a malicious link attached to it leading to a fake sign-on page as well as a sense of urgency. Allen ended up clicking on the link which was not blocked via firewall but fortunately did not insert any sensitive information. I believe this may be because of the sense of urgency created as well as typosquatting. Investigation showed that Allen was the only user to receive the email with a malicious link (https://m1crosoftsupport.co/login) attached.  

****Reason for Escalating the Alert:**** The malicious link was never detected or blocked by the firewall, raising cause for alarm on if any sensitive information was entered or if anything spread from outside Allen's machine (Although Allen seemingly never submitted any PII).  

****Recommended Remediation Actions:**** Add the malicious link to the firewall blacklist to prevent further cases of users clicking the same link. Training for employees could also be put into play to further educate them on phishing awareness.  
****List of Attack Indicators:****  
- Sender: no-reply@m1crosoftsupport.co  
- Attacker IP: 45.148.10.131  
- Malicious link: https://m1crosoftsupport.co/login  



