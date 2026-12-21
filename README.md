# Enterprise Application Security Assessment: SAST, DAST & DevSecOps Hardening

[![AppSec](https://img.shields.io/badge/Domain-Application%20Security%20%2F%20AppSec-red)](https://owasp.org/)
[![Standards](https://img.shields.io/badge/Standard-OWASP%20Top%2010%20%7C%20CVSS%20v3.1-orange)](https://owasp.org/www-project-top-ten/)
[![Tools](https://img.shields.io/badge/Tools-OWASP%20ZAP%20%7C%20SonarQube%20%7C%20Semgrep-blue)](https://www.zaproxy.org/)
[![Containers](https://img.shields.io/badge/Platform-Docker%20%7C%20Java%20Spring%20Boot-green?logo=docker&logoColor=white)](https://www.docker.com/)

A comprehensive enterprise Application Security (AppSec) audit and vulnerability remediation project evaluating containerized microservices across the software development lifecycle (SDLC). Combines **Static Application Security Testing (SAST)** and **Dynamic Application Security Testing (DAST via OWASP ZAP)** to detect, exploit, and remediate critical OWASP Top 10 vulnerabilities.

---

## 📌 Executive Summary & Assessment Scope

| Security Assessment Phase | Tooling & Methodology | Target Vulnerabilities Audited |
| :--- | :--- | :--- |
| **Static Code Analysis (SAST)** | Semgrep, SonarQube, Dependency-Check | Hardcoded credentials, insecure crypto, SQL injection, buffer overflows |
| **Dynamic Scanning (DAST)** | OWASP ZAP Automated Spider & Active Scanner | Cross-Site Scripting (XSS), IDOR, CSRF, broken access control, security headers |
| **Vulnerability Triaging** | CVSS v3.1 Base Scoring & Proof of Concept (PoC) | Elimination of false positives and prioritization of high/critical exploits |
| **Remediation & Patching** | Parameterized queries, input sanitization, CSP rules | Production-grade code refactoring eliminating exploitable attack surfaces |

---

## 🏗️ DevSecOps Automated Security Testing Pipeline

```mermaid
flowchart TD
    A["Developer Commit & Source Code"] --> B["SAST Gate: Static Analysis & Dependency Audit"]
    
    subgraph StaticPhase["Phase 1: Code-Level Triage"]
        B --> C1["Secret Detection: API Keys & Hardcoded Passwords"]
        B --> C2["Taint Analysis: SQLi & Command Injection Vectors"]
        B --> C3["SCA: Vulnerable Third-Party Dependencies (CVEs)"]
    end
    
    C1 & C2 & C3 --> D["Docker Container Build & Local Test Deployment"]
    
    D --> E["DAST Gate: OWASP ZAP Dynamic Attack Simulation"]
    
    subgraph DynamicPhase["Phase 2: Runtime Exploitation Triage"]
        E --> F1["Spidering: Endpoint Discovery & Attack Surface Mapping"]
        E --> F2["Active Scanning: Stored/Reflected XSS Payloads"]
        E --> F3["Session Security: Cookie Flags (HttpOnly, Secure, SameSite)"]
    end
    
    F1 & F2 & F3 --> G["Triaged CVSS Security Audit Report"]
    G --> H["Defensive Code Remediation & Security Gate Enforcement"]
```

---

## 🛡️ Key Vulnerabilities Audited & Remediated

1. **Injection Vulnerabilities (A03:2021 - SQLi):** Replaced concatenated dynamic queries with strict PreparedStatement ORM bindings.
2. **Cross-Site Scripting (A03:2021 - Stored & Reflected XSS):** Implemented contextual output encoding, robust sanitization libraries, and strict Content Security Policy (CSP) headers.
3. **Broken Object Level Authorization (BOLA / IDOR):** Enforced cryptographic session-bound token checks rather than trusting client-supplied database identifiers.
4. **Security Misconfigurations (A05:2021):** Hardened Spring Boot actuator endpoints, disabled default debug banners, and configured secure HTTP transport flags.

---

## 📂 Repository File Structure

```text
├── README.md                                                       # Master technical documentation
├── .gitignore                                                      # Excludes build artifacts (target/, .class, .jar)
├── reports/                                                        # Formal technical audit reports (All PDF)
│   ├── 01_Application_Security_Assessment_Report.pdf              # Comprehensive 2.4 MB SAST & DAST engineering report
│   ├── 02_OWASP_ZAP_Dynamic_Security_Scan_Report.pdf              # Verified OWASP ZAP automated vulnerability scan
│   └── 03_Static_Application_Security_Testing_SAST_Report.pdf     # 2.8 MB SAST tools comparative benchmark report
├── audit-evidence/                                                 # Screen captures of vulnerability verification
│   ├── 11.png                                                      # OWASP ZAP active scan alert tree
│   ├── 12.png                                                      # High-risk vulnerability details & payload
│   ├── 13.png                                                      # HTTP request/response tamper proof
│   ├── Webgoat sc all.png                                          # Target application exploit verification
│   └── DVMS SC ALL.png                                             # Security scanner console proof
└── vulnerable-app-target/                                          # Java Spring Boot microservice under audit
    ├── pom.xml                                                     # Dependency tree analyzed via dependency-check
    ├── Dockerfile                                                  # Containerization definition for isolated testing
    └── src/                                                        # Application source code examined during SAST
```

---

## 📑 Technical Deliverables & Audit Reports (All Viewable in Browser)

* 📄 **[01. Application Security Assessment Report (PDF)](./reports/01_Application_Security_Assessment_Report.pdf):** Full 2.4 MB technical report covering vulnerability identification, exploit PoCs, CVSS severity ratings, and remediation patches.
* 📄 **[02. OWASP ZAP Dynamic Scan Report (PDF)](./reports/02_OWASP_ZAP_Dynamic_Security_Scan_Report.pdf):** Detailed runtime vulnerability scan report outlining alert thresholds, URLs, and parameter vectors.
* 📄 **[03. SAST Tools Comparative Evaluation Report (PDF)](./reports/03_Static_Application_Security_Testing_SAST_Report.pdf):** Empirical benchmark comparing static code analyzers on precision, false-positive ratios, and rule coverage.

---

## 👤 Author & Academic Credits

* **Sai Charan**  
  *Student ID: 20041614*  
  *MSc in Cyber Security · Cybersecurity for Software Development (B9CY104)*  
  * [GitHub Profile](https://github.com/SaiCharan1198)
