\# Cyber Security Internship — Task 2



\## Phishing Email Analysis



\*\*Organization:\*\* Elevate Labs  

\*\*Analysis Date:\*\* 13 December 2026  

\*\*Domain:\*\* Cyber Security  

\*\*Task:\*\* Analyze a Phishing Email Sample



\---



\## Objective



To investigate a suspicious email, identify phishing characteristics, analyze email authentication mechanisms, inspect suspicious hyperlinks and understand social engineering techniques.



\## Tools Used



\- Gmail

\- Gmail Show Original

\- Google Admin Toolbox Messageheader

\- Windows Notepad

\- Windows Snipping Tool

\- Markdown

\- GitHub



\## Investigation Workflow



1\. Suspicious email collection from Gmail Spam.

2\. Sender identity examination.

3\. SPF, DKIM, DMARC and ARC analysis.

4\. Email header extraction and sanitization.

5\. Online email header analysis.

6\. SMTP routing investigation.

7\. Registration URL extraction.

8\. HTML hyperlink comparison.

9\. Contact email mismatch identification.

10\. Risk assessment and technical documentation.



\## Key Findings



| Security Indicator | Observation |

|---|---|

| SPF | PASS |

| DKIM | PASS |

| ARC | PASS |

| DMARC | FAIL, reported by Gmail |

| Sender domain inconsistency | Detected |

| HTML URL mismatch | Detected |

| Contact email mismatch | Detected |

| Urgency and scarcity | Detected |

| Unverified collaboration claims | Detected |

| Financial solicitation | Training fees applicable |

| File attachments | None identified |



\## Risk Assessment



\*\*Classification:\*\* Suspicious — Potential Phishing or Deceptive Marketing



\*\*Qualitative Risk Level:\*\* Moderate to High



The email contains multiple suspicious indicators. However, malicious intent, sender spoofing and URL reputation have not been conclusively established.



\## Repository Contents



| File | Description |

|---|---|

| README.md | Project overview |

| email\_headers.txt | Sanitized email header evidence |

| phishing\_email\_sample.txt | Redacted email sample summary |

| url\_analysis.md | Detailed hyperlink and contact analysis |

| phishing\_analysis\_report.md | Complete investigation report |

| screenshots/ | Practical investigation evidence |



\## Detailed Reports



\- \[Complete Phishing Analysis Report](phishing\_analysis\_report.md)

\- \[Suspicious URL Analysis](url\_analysis.md)

\- \[Sanitized Email Headers](email\_headers.txt)

\- \[Sanitized Email Sample](phishing\_email\_sample.txt)



\## Practical Evidence



\### 1. Suspicious Email Body



!\[Email Body](screenshots/01\_Email\_Body.png)



\### 2. Sender Details



!\[Sender Details](screenshots/02\_Sender\_Details.png)



\### 3. Email Authentication



!\[Email Authentication](screenshots/03\_Email\_Authentication.png)



\### 4. Online Header Analysis



!\[Header Analysis](screenshots/04\_Header\_Analysis.png)



\### 5. Email Routing Analysis



!\[Email Routing](screenshots/05\_Email\_Routing.png)



\### 6. Extracted Registration URL



!\[Extracted URL](screenshots/06\_Extracted\_URL.png)



\### 7. HTML URL Mismatch



!\[HTML URL Mismatch](screenshots/07\_HTML\_URL\_Mismatch.png)



\### 8. Contact Email Mismatch

# Cyber Security Internship — Task 2

## Phishing Email Analysis

**Organization:** Elevate Labs  
**Analysis Date:** 13 December 2026  
**Domain:** Cyber Security  
**Task:** Analyze a Phishing Email Sample

---

## Objective

To investigate a suspicious email, identify phishing characteristics, analyze email authentication mechanisms, inspect suspicious hyperlinks, and understand social engineering techniques.

## Tools Used

- Gmail
- Gmail Show Original
- Google Admin Toolbox Messageheader
- Windows Notepad
- Windows Snipping Tool
- Markdown
- GitHub

## Investigation Workflow

1. Suspicious email collection from Gmail Spam.
2. Sender identity examination.
3. SPF, DKIM, DMARC and ARC analysis.
4. Email header extraction and sanitization.
5. Online email header analysis.
6. SMTP routing investigation.
7. Registration URL extraction.
8. HTML hyperlink comparison.
9. Contact email mismatch identification.
10. Risk assessment and technical documentation.

## Key Findings

| Security Indicator | Observation |
|---|---|
| SPF | PASS |
| DKIM | PASS |
| ARC | PASS |
| DMARC | FAIL, reported by Gmail |
| Sender domain inconsistency | Detected |
| HTML URL mismatch | Detected |
| Contact email mismatch | Detected |
| Urgency and scarcity | Detected |
| Unverified collaboration claims | Detected |
| Financial solicitation | Training fees applicable |
| Grammatical inconsistencies | Detected |
| File attachments | None identified |

## Social Engineering Techniques

- Urgency through limited scholarship availability.
- Scarcity-based persuasion.
- Authority appeals using reputed institutions.
- Trust-building through references to multinational companies.
- Career incentives through internship and placement support claims.
- Encouragement to complete an external registration form.

## Risk Assessment

**Classification:** Suspicious — Potential Phishing or Deceptive Marketing

**Qualitative Risk Level:** Moderate to High

The email contains multiple suspicious indicators. However, malicious intent, sender spoofing and URL reputation have not been conclusively established.

## Repository Contents

| File | Description |
|---|---|
| README.md | Project overview |
| email_headers.txt | Sanitized email header evidence |
| phishing_email_sample.txt | Redacted email sample summary |
| url_analysis.md | Detailed hyperlink and contact analysis |
| phishing_analysis_report.md | Complete investigation report |
| 01–08 PNG files | Practical investigation evidence |

## Detailed Reports

- [Complete Phishing Analysis Report](phishing_analysis_report.md)
- [Suspicious URL Analysis](url_analysis.md)
- [Sanitized Email Headers](email_headers.txt)
- [Sanitized Email Sample](phishing_email_sample.txt)

---

## Practical Evidence

### 1. Suspicious Email Body

Examination of the email content, urgency, scholarship claims and registration request.

![Email Body](01_Email_Body.png)

### 2. Sender Details

Examination of the sender address, sending domain and signing domain.

![Sender Details](02_Sender_Details.png)

### 3. Email Authentication

Inspection of authentication results using Gmail Show Original.

![Email Authentication](03_Email_Authentication.png)

### 4. Online Header Analysis

Analysis of sanitized email headers using Google Admin Toolbox Messageheader.

![Header Analysis](04_Header_Analysis.png)

### 5. Email Routing Analysis

Investigation of mail server routing, SMTP communication and delivery delays.

![Email Routing](05_Email_Routing.png)

### 6. Extracted Registration URL

Identification of the registration hyperlink from the original email source without visiting the destination.

![Extracted URL](06_Extracted_URL.png)

### 7. HTML URL Mismatch

Identification of different URLs in the HTML href and title attributes.

![HTML URL Mismatch](07_HTML_URL_Mismatch.png)

### 8. Contact Email Mismatch

Identification of an inconsistency between the displayed contact email and the underlying mailto destination.

![Contact Email Mismatch](08_Contact_Email_Mismatch.png)

---

## Skills Demonstrated

- Phishing detection and investigation
- Email header analysis
- Email authentication interpretation
- SMTP routing analysis
- Suspicious URL extraction
- HTML source inspection
- Social engineering identification
- Security risk assessment
- Technical report writing
- Responsible evidence handling

## Security Recommendations

- Verify sender identities independently.
- Avoid interacting with suspicious hyperlinks.
- Confirm organizational claims through official sources.
- Never disclose sensitive information through unverified forms.
- Enable multifactor authentication.
- Report suspected phishing emails.

## Investigation Limitations

The investigation primarily relied on static email analysis. Destination ownership, live URL reputation and organizational partnerships were not independently verified.

Gmail reported DMARC failure, but the online header analyzer did not display a DMARC result. The exact cause remains unresolved.

Authentication results and hyperlink inconsistencies alone do not establish malicious intent or confirm sender spoofing.

## Ethical Disclaimer

This project is intended exclusively for educational and defensive cybersecurity purposes. The original email is retained privately, and suspicious URLs are defanged in written documentation.

## Conclusion

This investigation demonstrates how email authentication, sender examination, HTML inspection and social engineering analysis can help identify suspicious emails.

Successful email authentication does not necessarily establish the trustworthiness of email content.

---

**Task 2 — Practical Investigation Completed**



\*\*Task 2 — Practical Investigation Completed\*\*



