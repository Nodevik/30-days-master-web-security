# 30-days-master-web-security
focusing on offensive and defensive aspects of modern web apps — ideal for bug bounty, pentesting, and real-world web hacking mastery
## 📅 Week 1: Web App Fundamentals & Reconnaissance

### **Day 1: HTTP & Web App Basics**

- HTTP request structure (methods, headers, body)
- HTTP response structure (status codes)
- Difference between GET and POST
- Session management basics: cookies and tokens
- SOP (Same-Origin Policy), CORS

### **Day 2: Modern Web App Architecture**

- Web stack: Frontend (React, Angular), Backend (Node.js, Django)
- REST APIs and JSON
- Tools: Postman, curl, Burp
- CSP and how browsers enforce them

### **Day 3: Passive Recon**

- Subdomain enumeration: `Amass`, `Assetfinder`, `crt.sh`
- Web archive hunting: `waybackurls`, `gau`, `urlscan.io`
- Analyzing JavaScript files for endpoints

### **Day 4: Active Recon**

- Directory brute-forcing: `ffuf`, `gobuster`, `dirsearch`
- Parameter discovery: `Arjun`, `ParamSpider`
- Discovering hidden API routes

### **Day 5: URL Parameter Attacks**

- Open Redirect basics and payloads
- Host Header Injection basics
- SSRF introduction with internal endpoint probing

### **Day 6: Authentication Flaws**

- Cookie-based sessions
- JWT authentication: decoding, tampering
- Common bypasses: No rate-limit, OTP logic flaws, 2FA bugs

### **Day 7: Review + Practice Day**

- Practice on PortSwigger Labs (Authentication, Access Control)
- Watch bug bounty reports for real-world context

---

## 💥 Week 2: Input-Based Attacks

### **Day 8: Reflected & Stored XSS**

- JavaScript context injection: script, attribute, URL
- Bypassing filters, encoding tricks
- Tools: XSStrike, Dalfox

### **Day 9: DOM-based XSS + CSP Bypass**

- Sources and sinks in DOM XSS
- DOMPurify and CSP bypass via sandboxed JS frameworks
- AngularJS sandbox escapes

### **Day 10: IDOR (Insecure Direct Object Reference)**

- Accessing other users' data using predictable IDs
- Horizontal vs Vertical privilege escalation
- Tools: Autorize extension, Burp Repeater

### **Day 11: CSRF & Clickjacking**

- Cross-site request forgery basics
- SameSite cookie attribute defense
- Clickjacking with `iframe` and CSS tricks

### **Day 12: SSTI (Server-Side Template Injection)**

- Jinja2, Twig, Velocity: basic payloads
- From SSTI to RCE
- Tools: tplmap

### **Day 13: XXE (XML External Entity Injection)**

- Exploiting XML parsers
- Reading files, SSRF via XXE
- Out-of-band exfiltration with Burp Collaborator

### **Day 14: Practice Day**

- Labs: HackTheBox, PortSwigger Input-based attack category
- Review payloads and common bypasses

---

## 💣 Week 3: Critical Exploits - SQLi, RCE, SSRF, File Uploads

### **Day 15: SQLi (Part 1)**

- Error-based, UNION-based injection
- Bypassing filters with encodings
- Identifying injectable parameters

### **Day 16: SQLi (Part 2)**

- Blind SQLi (boolean, time-based)
- WAF bypass techniques
- Automation with sqlmap

### **Day 17: SSRF Attacks**

- Internal metadata access (`169.254.169.254`)
- DNS rebinding, port scanning via SSRF
- SSRF to RCE chaining examples

### **Day 18: Command Injection & RCE**

- Exploiting user input passed to OS commands
- Blind command injection (ping, delay)
- Web shell uploading and execution

### **Day 19: File Upload Vulnerabilities**

- MIME spoofing, bypassing front-end validation
- Uploading SVG with JS payload
- Exploiting image parsing libraries (Exiftool, ImageMagick)

### **Day 20: LFI/RFI + Deserialization Bugs**

- LFI -> Log poisoning
- PHP wrappers, RFI via remote URLs
- PHP, Python, Java deserialization basics

### **Day 21: Practice Day**

- Hack vulnerable apps: bWAPP, DVWA, Juice Shop
- Apply attack chaining (SSRF -> RCE, File Upload -> XSS)

---

## 🛡️ Week 4: Advanced Web Attacks, Defense & Real-World Prep

### **Day 22: Misconfigurations**

- Exposed admin panels, `.git` folders
- Public S3 buckets
- Verbose error messages, stack traces

### **Day 23: JWT Attacks**

- JWT structure & signature validation
- None algorithm attack
- HS256 to RS256 confusion

### **Day 24: Logic Bugs & Race Conditions**

- Coupon abuse, IDOR in workflows
- Race condition in money transfer, coupon usage
- Burp Turbo Intruder

### **Day 25: CSP, CORS, Clickjacking Defenses**

- Secure CSP rules: nonce, hash-based
- CORS misconfig examples
- Framebusting headers to prevent UI redress

### **Day 26: WAF Bypass Techniques**

- Encoding tricks, parameter pollution
- CL.TE and TE.CL for HTTP smuggling
- WAF fingerprinting tools

### **Day 27: API Security**

- OWASP API Top 10
- BOLA, Mass assignment
- Tools: Postman, Burp, GraphQL Voyager

### **Day 28: Real-World Bug Report Study**

- Analyze 3-5 HackerOne/Intigriti reports
- Extract root cause and payload
- Write short analysis of each

### **Day 29: Simulated Web App Pentest**

- Pick target from DVWA, Juice Shop
- Do full recon, exploit auth flaws, XSS, SSRF, etc.
- Create pentest notes

### **Day 30: Build Portfolio + Mindmap**

- Create a visual map of all attack categories
- Document tools, payloads, methods
- Optional: Write blog or Notion notes

---

## 🛠️ Tools You’ll Use

- Burp Suite, Postman, curl, httpx
- ffuf, gobuster, arjun, paramspider
- XSStrike, sqlmap, jwt_tool, tplmap
- Nuclei, Amass, Dalfox, wfuzz

---

## 🔮 Learning Resources

- PortSwigger Web Security Academy
- TryHackMe (https://tryhackme.com)
- HackTricks (https://book.hacktricks.xyz/)
- PayloadsAllTheThings
- Instagram : [CyberWizard](https://www.instagram.com/_cyberwizard_/) & [PentestWizard](https://www.instagram.com/pentestwizard/)
- Telegram : (https://t.me/cyberwizard123)

---
