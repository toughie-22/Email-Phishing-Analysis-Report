# 📧 Email Phishing Analysis Report

A professional cybersecurity project report documenting the investigation and analysis of a real-world phishing email. Built as a static, single-page interactive report using HTML and CSS.

---

## 🔍 Project Overview

This project presents a detailed forensic analysis of a phishing email, covering:

- **Email Header Analysis** – Tracing the origin of the email using header metadata and MX Toolbox
- **Sender Spoofing Detection** – Identifying discrepancies between the display name and actual sender address
- **Link & URL Investigation** – Analysing embedded malicious URLs and redirect chains
- **Evidence Collection** – Screenshots and annotated evidence supporting the findings
- **Risk Assessment & Recommendations** – Actionable steps to mitigate phishing threats

---

## 🛠️ Built With

- **HTML5** – Semantic structure
- **CSS3** – Dark-themed, responsive styling with glassmorphism effects
- **Vanilla JavaScript** – Interactive UI elements

---

## 📁 Project Structure

```
Email_Phishing/
├── index.html               # Main report page
├── evidence1.png            # Email header screenshot evidence
├── evidence2.png            # Supporting analysis evidence
├── mxtoolbox_analysis_1.png # MX Toolbox header analysis results
└── README.md                # Project documentation
```

---

## 🚀 Live Demo

> Open `index.html` directly in your browser to view the full interactive report.

---

## 🎯 Key Findings

| Indicator | Finding |
|-----------|---------|
| Sender Domain | Spoofed / Mismatched |
| SPF Record | Fail |
| DKIM Signature | Not present |
| DMARC Policy | None |
| Malicious Links | Detected |

---

## 📚 Skills Demonstrated

- Email Forensics
- Phishing Identification & Analysis
- OSINT (Open Source Intelligence)
- Cybersecurity Reporting
- DMARC / SPF / DKIM Protocol Understanding

---

## 👤 Author

**toughie-22**  
Cybersecurity Enthusiast | SOC Analyst in Training  
[GitHub Profile](https://github.com/toughie-22)

---

> ⚠️ *This report is for educational purposes only. All phishing samples were analysed in a controlled environment.*
