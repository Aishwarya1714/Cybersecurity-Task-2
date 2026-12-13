\# Task 2 — Phishing Email Analysis Report



\*\*Internship:\*\* Elevate Labs Cyber Security Internship  

\*\*Task:\*\* Analyze a Phishing Email Sample  

\*\*Analysis Date:\*\* 13 December 2026  

\*\*Environment:\*\* Windows  

\*\*Investigation Method:\*\* Static Email and Header Analysis



\---



\## 1. Executive Summary



This investigation analyzes a suspicious training and internship promotional email obtained from the Gmail Spam folder.



The email uses institutional collaboration claims, reputed company names, limited scholarship availability and registration requests to persuade students to participate in a paid training program.



Technical analysis identified authentication concerns, inconsistent hyperlink attributes and mismatched contact email addresses.



\*\*Final Classification:\*\* Suspicious — Potential Phishing or Deceptive Marketing  

\*\*Estimated Risk Level:\*\* Moderate to High  

\*\*Confirmed Malicious Activity:\*\* Not established



The risk classification is a qualitative assessment based on observed indicators rather than a verified malware or threat intelligence verdict.



\## 2. Objective



\- Identify common phishing characteristics.

\- Examine sender identity and potential spoofing indicators.

\- Analyze email authentication and routing information.

\- Inspect suspicious hyperlinks and contact details.

\- Identify social engineering techniques.

\- Recommend appropriate preventive measures.



\## 3. Tools and Technologies



| Tool | Purpose |

|---|---|

| Gmail | Suspicious email collection |

| Gmail Show Original | Authentication and raw source inspection |

| Google Admin Toolbox | Email header and routing analysis |

| Windows Notepad | Plain-text and HTML source inspection |

| Windows Snipping Tool | Evidence collection |

| Markdown | Technical documentation |

| GitHub | Project documentation and submission |



\## 4. Email Sample Information



| Parameter | Details |

|---|---|

| Source | Gmail Spam Folder |

| Received date | 03 December 2026 |

| Received time | 9:54 PM IST |

| Sender | spoorthi2025\[at]ajimmangalore\[.]ac\[.]in |

| Recipient | Redacted for privacy |

| Claimed organization | Corizo in collaboration with IIT Bombay |

| Email purpose | Training and internship registration |

| Financial component | Training fees applicable |

| Attachments | No file attachments identified |

| Email format | Plain text and HTML |



\### Subject



Urgent Notice | Private University : ALL SEMESTER STUDENTS KINDLY ENROLL : CORIZO x IIT BOMBAY-Endorsed Training \& Internship + (Placement Support)



\## 5. Investigation Methodology



1\. Selected a suspicious email from Gmail Spam.

2\. Examined the sender information and email content.

3\. Inspected Gmail authentication results.

4\. Downloaded the original EML source.

5\. Sanitized sensitive email header information.

6\. Analyzed headers using Google Admin Toolbox.

7\. Examined email routing and delivery information.

8\. Extracted registration URLs from the email source.

9\. Compared HTML hyperlink attributes.

10\. Identified contact email inconsistencies.

11\. Documented findings using screenshot evidence.



\## 6. Sender Identity Analysis



The sender uses the domain `ajimmangalore.ac.in`, whereas the email promotes Corizo and claims collaboration with IIT Bombay.



The sender domain does not directly correspond to either promoted organization.



This discrepancy warrants independent verification of the sender's relationship with the organizations mentioned.



However, the domain difference alone does not establish sender impersonation or email spoofing.



\### Evidence



!\[Sender Details](screenshots/02\_Sender\_Details.png)



\## 7. Email Authentication Analysis



| Mechanism | Result | Interpretation |

|---|---|---|

| SPF | PASS | Sending server was authorized for the envelope sender domain |

| DKIM | PASS | Email signature passed the recorded verification |

| DMARC | FAIL | Gmail reported a DMARC authentication failure |

| ARC | PASS | Recorded ARC validation passed |

| TLS | Enabled | Email transport was encrypted |



\### Technical Findings



\- Sending server IP: 209.85.220.65

\- SPF domain: ajimmangalore.ac.in

\- DKIM signing domain: ajimmangalore-ac-in.20260707.gappssmtp.com



The DKIM signing domain differs from the visible sender domain.



Gmail reported DMARC FAIL, but the raw Authentication-Results header did not explicitly include a DMARC result, and Google Admin Toolbox did not display one.



The exact reason for the reported DMARC failure remains unresolved. The DKIM domain difference alone is insufficient to explain it because aligned SPF can also satisfy DMARC.



Successful SPF, DKIM and ARC results do not guarantee that email content is trustworthy.



\### Gmail Authentication Evidence



!\[Email Authentication](screenshots/03\_Email\_Authentication.png)



\### Online Header Analysis Evidence



!\[Header Analysis](screenshots/04\_Header\_Analysis.png)



\## 8. Email Routing Analysis



| Parameter | Observation |

|---|---|

| Sending mail server | mail-sor-f65.google.com |

| Receiving mail server | mx.google.com |

| Routing entries | 4 |

| Protocol observed | SMTP |

| Delivery delay | 3 seconds |

| Mail infrastructure | Google |



The routing analysis indicates that the email was transported through Google's mail infrastructure.



Legitimate mail infrastructure can also be used to distribute suspicious messages. Therefore, successful delivery does not establish content legitimacy.



The observed sending server IP is not necessarily the original sender's device IP.



\### Evidence



!\[Email Routing](screenshots/05\_Email\_Routing.png)



\## 9. Suspicious URL Analysis



The registration hyperlink is displayed as Apply Now.



| Attribute | Extracted value |

|---|---|

| Actual href | hxxps://forms\[.]gle/MdWHWLvU12RWFxXz7 |

| HTML title | hxxps://forms\[.]gle/tki52NqFCE82dmNbA |

| Observation | Different URLs within the same hyperlink |



The href attribute determines the actual navigation destination, while the title attribute provides supplementary information.



The inconsistency could indicate misleading hyperlink information or an incorrectly edited email template.



Google Forms is a legitimate platform, but its presence does not establish the legitimacy of an individual form.



\### Evidence



!\[Extracted URL](screenshots/06\_Extracted\_URL.png)



!\[HTML URL Mismatch](screenshots/07\_HTML\_URL\_Mismatch.png)



\## 10. Contact Email Inconsistency



| Parameter | Observation |

|---|---|

| Displayed contact | chandana\[at]corizo\[.]work |

| Actual mailto destination | Vasanthan\[at]corizo\[.]info |

| Username mismatch | Detected |

| Domain mismatch | Detected |



The displayed contact address differs from the underlying mailto destination.



This could cause recipients to communicate with an unintended email address.



\### Evidence



!\[Contact Email Mismatch](screenshots/08\_Contact\_Email\_Mismatch.png)



\## 11. Identified Phishing Indicators



| ID | Indicator | Supporting observation |

|---|---|---|

| PI-01 | Urgency | Urgent Notice and REGISTER NOW |

| PI-02 | Scarcity | ONLY 11 SCHOLARSHIP SLOT LEFT |

| PI-03 | Authority appeal | Claimed IIT Bombay collaboration |

| PI-04 | Brand-based persuasion | Names of reputed multinational companies |

| PI-05 | Sender inconsistency | Sender domain differs from promoted organizations |

| PI-06 | Authentication concern | Gmail reported DMARC FAIL |

| PI-07 | Concealed destination | Generic Apply Now hyperlink |

| PI-08 | URL inconsistency | Different href and title URLs |

| PI-09 | Contact inconsistency | Displayed email differs from mailto destination |

| PI-10 | Financial solicitation | Training fees are applicable |

| PI-11 | Generic targeting | Private University wording |

| PI-12 | Grammatical inconsistency | ONLY 11 SCHOLARSHIP SLOT LEFT |

| PI-13 | Spam classification | Message was located in Gmail Spam |



These indicators vary in significance. Individually, several may occur in legitimate marketing emails. Their combination warrants additional caution.



\### Email Content Evidence



!\[Email Body](screenshots/01\_Email\_Body.png)



\## 12. Social Engineering Techniques



\### Urgency



The message encourages students to register immediately, potentially reducing the time available for independent verification.



\### Scarcity



The claim of only 11 remaining scholarship slots creates pressure to act quickly.



\### Authority and Trust



The message references IIT Bombay and reputed companies to increase perceived credibility.



\### Career-Based Persuasion



Training, internships and placement assistance are presented as attractive opportunities for students seeking employment.



\### Financial Solicitation



The message promotes scholarship availability while also stating that training fees are applicable.



\## 13. Potential Security Impact



If the email or registration form were malicious, possible consequences could include:



\- Unauthorized collection of personal information.

\- Financial loss through fraudulent payments.

\- Exposure of student contact information.

\- Follow-up phishing attempts.

\- Social engineering through telephone calls.

\- Identity misuse.

\- Communication with unintended recipients.



No such consequences were confirmed during this investigation.



\## 14. Risk Assessment



| Risk category | Qualitative assessment |

|---|---|

| Social engineering | High |

| Sender identity concern | Moderate |

| Authentication concern | Moderate |

| Hyperlink inconsistency | High |

| Contact inconsistency | High |

| Potential financial exposure | Moderate to High |

| Malware risk | Unknown |

| Overall suspicion | Moderate to High |



These ratings represent qualitative investigative judgments, not measured probabilities or confirmed attack severity.



\## 15. Recommended Preventive Measures



\- Avoid interacting with suspicious registration links.

\- Independently verify the sender's identity.

\- Confirm institutional partnerships through official sources.

\- Do not submit credentials or sensitive personal information.

\- Verify payment requests before transferring money.

\- Enable multifactor authentication.

\- Report suspected phishing emails.

\- Maintain updated security software.

\- Conduct regular phishing awareness training.



\## 16. Investigation Limitations



\- The investigation primarily used static email analysis.

\- An unintended link opening was reported; no form submission was reported.

\- The destination content and ownership were not independently verified.

\- Live URL reputation was not tested.

\- Claimed institutional and corporate partnerships were not independently verified.

\- The precise cause of Gmail's reported DMARC failure remains unresolved.

\- Redacted headers were used for online analysis and cannot independently validate the original cryptographic signatures.

\- Malicious intent, sender spoofing and financial fraud were not conclusively established.



\## 17. Privacy and Responsible Handling



The original email is retained privately.



Personal recipient information and unique message identifiers are excluded from public documentation. Suspicious URLs are defanged in written reports to prevent accidental navigation.



The investigation is intended solely for educational and defensive cybersecurity purposes.



\## 18. Key Learning Outcomes



\- Understanding SPF, DKIM, DMARC and ARC.

\- Interpreting email headers and SMTP routing.

\- Recognizing social engineering techniques.

\- Inspecting raw HTML hyperlinks.

\- Identifying contact email inconsistencies.

\- Documenting security findings using technical evidence.

\- Distinguishing suspicious indicators from confirmed malicious activity.

\- Applying privacy-conscious evidence handling.



\## 19. Conclusion



The analyzed email contains multiple characteristics associated with phishing and deceptive promotional campaigns.



The most significant findings include Gmail's reported DMARC failure, inconsistent hyperlink attributes, mismatched contact email addresses and urgency-based social engineering.



Although the email uses legitimate mail infrastructure and contains successful authentication checks, these factors do not guarantee the legitimacy of its claims or content.



Based on the available evidence, the email should be treated as suspicious until the sender, partnerships and registration destination are independently verified.



\## 20. References



\- Google Admin Toolbox: https://toolbox.googleapps.com/apps/messageheader/

\- Gmail Help — Email Headers: https://support.google.com/mail/answer/22454

\- Original suspicious email source (retained privately)

\- Sanitized email header evidence: email\_headers.txt

\- Sanitized email sample: phishing\_email\_sample.txt

\- Detailed URL investigation: url\_analysis.md

\- Screenshot evidence: screenshots/



\---



\*\*Task Status:\*\* Practical investigation completed  

\*\*Purpose:\*\* Cybersecurity education and phishing awareness

