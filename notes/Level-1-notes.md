# Mobile Digital Forensics — Master Topic Tracker
**Investigator:** Salman Nafees Khan  
**Setup:** Windows 10 (Native Lightweight Tools) | **Goal:** Job-Ready Mobile Forensics & Incident Response

---

## Level 1: Evidence Preservation & Legal Rules
- [x] **1.1 Theory:** Volatile (RAM) vs. Non-Volatile Data & BFU vs. AFU Lock States
- [x] **1.2 Theory:** Cryptographic Hashing (MD5 & SHA-256) & Evidence Integrity
- [x] **1.3 Lab:** Hash 3 test files with **HashMyFiles** & verify hash changes after editing 1 character
- [x] **1.4 Theory:** Chain of Custody, Write-Blocking & First-Responder Seizure Rules
- [x] **1.5 Theory:** Indian Cyber Law — IT Act 2000 & Section 63 of Bharatiya Sakshya Adhiniyam (BSA)
- [x] **1.6 Lab:** Install **ADB** & **DB Browser for SQLite** on Windows 10 and extract a basic logical backup
- [x] **1.7 Milestone Note:** Write a 1-page summary in my own words on seizing & preserving an Android phone

---

## Level 2: Android Storage, File Systems & Deleted Data Recovery
- [ ] **2.1 Theory:** Android Partitions (`boot`, `system`, `vendor`, `userdata`, `persist`) & Acquisition Modes (Logical vs. EDL/BROM)
- [ ] **2.2 Theory:** File Systems (**EXT4 & F2FS**) & how "Deleted" files hide in unallocated space
- [ ] **2.3 Theory:** File Carving & Magic Bytes (Hex headers for JPG, PDF, APK, SQLite)
- [ ] **2.4 Lab:** Use **HxD Hex Editor** to identify disguised files by their Magic Bytes
- [ ] **2.5 Theory:** SQLite Database Internals, **WAL (Write-Ahead Logging)** & `-journal` files
- [ ] **2.6 Theory:** Unix Epoch & WebKit Timestamps (converting raw numbers to IST)
- [ ] **2.7 Lab:** Open sample `mmssms.db` & `contacts2.db` in **DB Browser for SQLite** and run `SELECT`/`WHERE` queries
- [ ] **2.8 Lab:** Inspect `.thumbnails` & raw `.db-wal` files to recover deleted artifacts
- [ ] **2.9 Milestone Note:** Write a short guide on SQLite WAL recovery & Magic Bytes

---

## Level 3: Timeline & User Activity Reconstruction (Scam Calls & Fraud)
- [ ] **3.1 Theory:** How Android logs Calls, USSD Codes (`*21*#`), SMS/OTPs & App Usage (`usagestats`)
- [ ] **3.2 Theory:** How GSM Call Forwarding & Remote Access Apps (AnyDesk/RustDesk) operate
- [ ] **3.3 Lab:** Install **ALEAPP** on Windows 10 and parse a sample Android image from **Digital Corpora**
- [ ] **3.4 Lab:** Cross-verify ALEAPP HTML timeline results manually inside **DB Browser for SQLite**
- [ ] **3.5 Theory + Lab:** Basic iOS Backup Forensics (`Manifest.db` & **iLEAPP** on a sample backup)
- [ ] **3.6 Milestone Case Report #1:** Write a full PDF/Markdown timeline report for a *"Money Deducted After Phone Call"* case

---

## Level 4: Web, Phishing, Account Hijacking & OSINT Tracing
- [ ] **4.1 Theory:** Phishing Pages, Session Cookies, WhatsApp Linked Devices & Notification Listeners
- [ ] **4.2 Theory:** DNS, IP Addresses, WHOIS, SSL Certificates & Tracing Attacker Domains
- [ ] **4.3 Lab:** Extract browser `History` & `Cookies` SQLite tables from a sample extraction
- [ ] **4.4 Lab:** Trace a malicious domain/IP using **VirusTotal**, **Whois**, and **SecurityTrails**
- [ ] **4.5 Theory + Lab:** Google Account Takeout logs & Telecom CDR (Call Detail Record) timestamp matching
- [ ] **4.6 Milestone Case Report #2:** Write a full investigation report tracing a WhatsApp/Social Media phishing link

---

## Level 5: Malicious APK & Spyware Dissection (Code Forensics)
- [ ] **5.1 Theory:** Inside an APK (`AndroidManifest.xml`, `classes.dex`, native `.so` libraries)
- [ ] **5.2 Theory:** High-Risk Permissions (`READ_SMS`, `BIND_ACCESSIBILITY_SERVICE`, `DEVICE_ADMIN`) & Icon Hiding
- [ ] **5.3 Theory:** How Indian Scam APKs Exfiltrate Data (HTTP POST, Telegram Bot API, Firebase)
- [ ] **5.4 Lab:** Scan a live test phone via ADB (`pm list packages -3`, `dumpsys accessibility`, `dumpsys netstats`)
- [ ] **5.5 Lab:** Decompile a sample scam APK from **MalwareBazaar** in **JADX-GUI** and extract hardcoded C2 URLs / Telegram tokens
- [ ] **5.6 Lab:** Trace the extracted Telegram Bot / C2 Server clues using OSINT tools
- [ ] **5.7 Milestone Case Report #3:** Publish a complete *"Malicious Android APK Tear-Down Report"* on GitHub

---

## Level 6: Python Automation & Job-Ready Portfolio
- [ ] **6.1 Theory:** How Python scripts automate ADB commands and parse SQLite/XML artifacts
- [ ] **6.2 Capstone Project:** Build a lightweight **Python + ADB Android Triage Scanner** script
- [ ] **6.3 Certifications:** Complete free **Autopsy 8-Hour Training** & **Belkasoft Mobile Forensics** certificates
- [ ] **6.4 Portfolio Polish:** Pin top 3 Case Reports + Python Scanner on GitHub & build a 1-page resume

---

## My Study Notes (Written in My Own Words)
- **1.1:** RAM is volatile memory—if a phone dies or reboots, AFU decryption keys and live network clues vanish forever. Always keep the phone charged and in Airplane Mode.
- **1.2:** *(Write your notes here as you complete each topic!)*

