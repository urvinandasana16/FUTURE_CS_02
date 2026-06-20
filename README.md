# Phishing Email Detection & Awareness System

## Overview
This project documents the analysis of a suspicious email to identify phishing indicators, assess its risk level, and provide awareness recommendations for users and organizations.

The assessment was performed using passive and non-intrusive techniques. No links were clicked and no attachments were executed.

## Project Objective
- Identify phishing indicators in a suspicious email
- Analyze sender details, email headers, and embedded links
- Verify the email/domain reputation using VirusTotal
- Classify the risk level of the email
- Provide recommendations to prevent phishing attacks

## Sample Email Details
- *Subject:* Urgent: Verify Your Account to Avoid Suspension
- *Sender:* support@secure-verify-login.com
- *Assessment Type:* Passive Phishing Email Analysis
- *Risk Level:* High – Confirmed Phishing

## Tools Used
- Gmail Show Original / Header Inspector
- Email Header Analyzer
- VirusTotal
- Browser DevTools

## Phishing Indicators Identified
- Unofficial and suspicious sender domain
- Generic greeting: “Dear User”
- Urgency and fear-based subject line
- “Verify My Account” button hiding the actual destination URL
- Artificial deadline: “within 24 hours”
- Missing SPF, DKIM, and DMARC alignment
- Domain/email flagged by multiple security vendors on VirusTotal

## Threat Intelligence Result
VirusTotal flagged the sample as malicious.

- *Detection Ratio:* 14/94 security vendors
- *Classification:* Credential-stealing phishing email
- *Risk Level:* High

## Key Recommendations

### For End Users
- Do not click suspicious links or buttons.
- Check the complete sender email address.
- Hover over links before opening them.
- Report suspicious emails as phishing.
- Enable Multi-Factor Authentication (MFA).

### For Organizations
- Implement SPF, DKIM, and DMARC.
- Use an email security gateway.
- Conduct phishing-awareness training.
- Block suspicious and look-alike domains.
- Use threat-intelligence tools for email monitoring.

## Conclusion
The analyzed email was classified as a high-risk phishing attempt based on manual inspection and VirusTotal detections. The email uses common social-engineering techniques such as urgency, fear, generic greetings, and a credential-harvesting call-to-action.

## Author
*Urvi Nandasana*  
Cyber Security Intern – Future Interns

## Project Report
The complete analysis report is available in this repository:

Task-2_Phishing_Email_Detection_and_Awareness_System_Urvi_Nandasana.pdf
