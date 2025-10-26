🛡️ Task 3: Nessus Essentials Basic Vulnerability Scan

 ## 🎯 Goal
 Using **Nessus Essentials**, conduct a vulnerability scan on the local system and record the main findings along with easy fixes.
 ---

 ## ⚙️ Actions Taken
 1. Installed **Nessus Essentials** and went to `https://localhost:8834/` to access it.
 2. A new **Basic Network Scan** was made with the local IP (localhost) as its target.
 3. A **full scan** was initiated, and it took about seven minutes to finish.
 4. Examined the **scan report** and found weaknesses.
 5. Investigated solutions for every problem and compiled findings.
 ---

 ## 🧾 Summary of Findings 
 | Severity | Count | Description |
 |-----------|--------|-------------|
 | Critical  | 0      | None found |
 | High      | 0      | None found |
 | Medium    | 2      | SMB Signing Is Not Necessary, SSL Certificate Cannot Be Trusted |
 | Info      | 61     | Configuration details only |
---

## 🔍 Key Vulnerabilities & Fixes
**1. SMB Signing Not Required (Medium)**  
- *Risk:* Possible Man-in-the-Middle attacks on SMB traffic.  
- *Fix:* Enable SMB signing in local security policies (`gpedit.msc`).  

**2. SSL Certificate Cannot Be Trusted (Medium)**  
- *Risk:* Untrusted SSL certificate on localhost.  
- *Fix:* Install a valid CA-signed certificate (can ignore for local Nessus).  
---

## 🖼️ Evidence
Included screenshots: 
- Scan summary  
- Vulnerability report  
---

## ✅ Conclusion
The scan detected only **2 medium vulnerabilities** and **no critical issues**.  
After applying mitigations, the system is considered **secure with minimal risk**.
---

**1. SMB Signing Not Required (Medium)** - *Risk:* Potential Man-in-the-Middle attacks on SMB traffic are one of the main vulnerabilities and solutions.  
 The solution is to enable SMB signing in the local security policies (`gpedit.msc`).  

 **2. SSL Certificate Untrustworthy (Medium)** - *Dangers: * Untrusted SSL certificate on localhost.  
 Installing a valid CA-signed certificate (which local Nessus can disregard) is the *fix.  
 ---

 ## Proof
 Screenshots included: 
 A vulnerability report and a scan summary  
 ---

 ## Final Thoughts
 Only **two medium vulnerabilities** and **no critical issues** were found by the scan.  
 The system is regarded as **secure with minimal risk** following the implementation of mitigations
 ---
 
**Report:** `local vulnerability scan Report.pdf`  
**Tool Used:** Tenable Nessus Essentials  
