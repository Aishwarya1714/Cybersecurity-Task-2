\# Suspicious URL Analysis



\## 1. Objective



To identify suspicious hyperlinks and inconsistencies within the email using static analysis of its plain-text and HTML source.



\## 2. Tools Used



\- Gmail

\- Windows Notepad

\- Original EML email source

\- Manual HTML inspection



\## 3. Extracted Registration URL



| Parameter | Observation |

|---|---|

| Displayed text | Apply Now |

| Extracted URL | `hxxps://forms\[.]gle/MdWHWLvU12RWFxXz7` |

| Domain | forms.gle |

| Link type | Google Forms shortened URL |

| Claimed purpose | Training and internship registration |

| Malicious reputation | Not verified |



Although Google Forms is a legitimate service, it can also be misused to collect personal information.



\## 4. HTML Hyperlink Mismatch



The original HTML source contains two different URLs within the same hyperlink element.



| HTML attribute | Extracted value |

|---|---|

| href | `hxxps://forms\[.]gle/MdWHWLvU12RWFxXz7` |

| title | `hxxps://forms\[.]gle/tki52NqFCE82dmNbA` |

| Anchor text | Apply Now |

| Result | URL mismatch detected |



The href attribute determines the actual navigation destination, while the title attribute provides supplementary information.



The inconsistency reduces confidence in the hyperlink. However, it could also result from a template or editing error.



\## 5. Contact Email Mismatch



| Parameter | Extracted value |

|---|---|

| Displayed contact | chandana\[at]corizo\[.]work |

| Actual mailto destination | Vasanthan\[at]corizo\[.]info |

| Username mismatch | Yes |

| Domain mismatch | Yes |



This inconsistency could redirect communication to an unintended recipient.



\## 6. Potential Security Risks



\- Unauthorized collection of personal information.

\- Social engineering through registration forms.

\- Potential financial fraud involving training fees.

\- Misleading hyperlink information.

\- Communication with unintended recipients.

\- Misuse of trusted organizations and online services.



These are potential risks, not confirmed attack outcomes.



\## 7. Screenshot Evidence



\### Extracted URL



!\[Extracted URL](screenshots/06\_Extracted\_URL.png)



\### HTML URL Mismatch



!\[HTML URL Mismatch](screenshots/07\_HTML\_URL\_Mismatch.png)



\### Contact Email Mismatch



!\[Contact Email Mismatch](screenshots/08\_Contact\_Email\_Mismatch.png)



\## 8. Recommended Precautions



\- Avoid interacting with suspicious registration forms.

\- Verify claimed partnerships through official institutional websites.

\- Independently verify the sender and contact information.

\- Do not disclose credentials, financial information or sensitive personal data.

\- Report suspected phishing emails.



\## 9. Analysis Limitations



The investigation relied on static email source analysis. No form was submitted, and the destination content, ownership and live URL reputation were not independently verified.



All URLs in this document have been defanged for safety.



\## 10. Conclusion



The registration hyperlink mismatch and contact email inconsistency are significant warning signs. Combined with urgency, scarcity and unverified collaboration claims, these findings justify treating the email as suspicious.



Confirmed malicious activity has not been established.

