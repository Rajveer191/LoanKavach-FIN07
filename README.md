# LoanKavach-FIN07
LoanKavach (FIN07): 100% On-Device, Privacy-First Regional-Language (English, Gujarati, Hindi) Fake-Loan Message &amp; Suspicious Link Checker built for HACKDAY 2.0.

# 🛡️ LoanKavach (FIN07)

**Regional-Language Fake-Loan Message & Link Checker** — *100% On-Device, Zero Upload, Privacy-First.*

> Built for **HACKDAY 2.0** | Problem Statement ID: **FIN07**

---

## 🚨 Problem Statement
Fake instant-loan messages and phishing links are spreading rapidly across SMS and WhatsApp in regional languages. Most cyber-safety tools are English-only or require uploading sensitive messages to a cloud server.

## 💡 Proposed Solution
**LoanKavach** is a lightweight, client-side web application that scans suspicious loan offers directly inside the user's browser:
- **Zero Backend / Zero Upload:** Messages never leave your device.
- **Auto-Defanging:** Converts suspicious URLs (`hxxps://...[.]`) into safe, non-clickable plain text.
- **3 Languages Supported:** English, **ગુજરાતી**, and **हिंदी**.
- **Explainable 0–100 Risk Score:** Highlights exact red flags with safe next steps (`1930` / `cybercrime.gov.in`).

---

## ⚙️ How the Scoring Engine Works
| Verdict | Score Range | Action |
| :--- | :---: | :--- |
| **LOW RISK** | `0 – 24` | Likely safe; still verify via official bank app. |
| **SUSPICIOUS** | `25 – 59` | Warning signs or link anomalies found. Be careful. |
| **HIGH RISK** | `60 – 100` | Strong scam patterns detected. Do not click or pay. |

### Key Detection Rules
- Unrealistic promises (`0% interest`, `no CIBIL`, `instant loan`) → **+25 pts**
- Upfront fee traps (`processing fee`, `advance`, `via UPI`) → **+30 pts**
- Urgency pressure (`urgent`, `last chance`, `within 1 hour`) → **+20 pts**
- Shortened URLs (`bit.ly`, `tinyurl`, `rb.gy`) → **+30 pts**
- High-risk TLDs (`.xyz`, `.top`, `.tk`, `.loan`) → **+35 pts**
- Raw IP links / `.apk` downloads → **+40 pts**
- Error / redirect anomalies (`404`, `redirect_uri_mismatch`, `error=`) → **+25 pts**
- External links (`https://`, `www.`) → **+15 pts**

---

## 🛠️ Tech Stack
- **Frontend:** HTML5, CSS3 (Dark Cyber-Brutalism UI), Vanilla JavaScript
- **Hosting:** GitHub + Vercel
- **Privacy:** 100% Client-Side (Zero API / Zero Database)

---

## 🚀 Live Demo & Submission
- **Source Code:** `github.com/Rajveer191/LoanKavach-FIN07`
- **Hosted on:** Vercel
- **License:** MIT (Built for educational & hackathon demo use)
