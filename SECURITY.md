# Vulnerability Disclosure Policy

**General Data Technology Co., Ltd. (GBase)** values the role of security researchers, customers, and the open-source community in keeping our database products secure. We follow **Coordinated Vulnerability Disclosure (CVD)** practices and welcome responsible reports of suspected security vulnerabilities.

---

## 1. Reporting a Vulnerability

Please report suspected vulnerabilities **privately** before any public disclosure by emailing:

* **Email:** `buyatao@gbase.cn`
* **Subject Format:** `[Vulnerability Report] <Product Name & Version> - <Brief Summary>`
* **PGP Encryption (Optional):** If you require encrypted communication, please request our current PGP public key in your initial email or refer to this repository once published.

**Please do not** submit security vulnerabilities through public GitHub issues, forums, or general customer support channels.

---

## 2. What to Include in Your Report

To help our Product Security Incident Response Team (PSIRT) reproduce and assess the issue quickly, please include:

1. **Product & Version:** Exact product name (e.g., `GBase 8s`, `GBase 8a`, `GBase 8c`) and affected version/build number.
2. **Vulnerability Type & Component:** Affected module, API, SQL parser/function, or configuration.
3. **Reproduction Steps / Proof of Concept (PoC):** Step-by-step instructions, sample queries, or minimal PoC code.
4. **Impact Assessment:** What an attacker can achieve (e.g., Remote Code Execution, Privilege Escalation, Denial of Service, Information Disclosure).
5. **Reporter Information:** Your name/handle, organization (if applicable), and any preferred acknowledgment name or disclosure timeline.

**Privacy Notice (Reporter Information):** Reports are received and handled by General Data Technology Co., Ltd. (contact: `buyatao@gbase.cn`). We use the name, organization, and contact details you provide only to validate and fix the reported vulnerability and to communicate with you. We retain this information for up to 3 years after the vulnerability report is closed, or as required by applicable law. You may request access to, correction of, or deletion of your information by contacting `buyatao@gbase.cn`.

---

## 3. Response & Disclosure Timeline

* **Initial Acknowledgment:** We will acknowledge receipt of private vulnerability reports within **3 business days** (and provide a tracking reference). For vulnerabilities that have already been publicly disclosed, we will respond within **72 hours**.
* **Triage & Assessment:** Within **7 business days**, our security team will validate the report, determine severity using **CVSS v3.1**, and keep you informed of remediation progress.
* **Remediation & Coordinated Disclosure:** We aim to resolve confirmed vulnerabilities and publish security fixes within **90 days** of validation (or an agreed timeline for complex database kernel changes).
* **CVE Assignment, Record Publication & Advisory:** Upon patch release (or coordinated public disclosure), we assign or coordinate a **CVE ID**, publish the corresponding **CVE Record** to the CVE List (via MITRE CNA-LR or our CNA process once onboarded), and publish a formal Security Advisory with credit to the reporter (if desired).

---

## 4. Scope & Exclusions

* **In Scope:** Actively supported releases of GBase database products and official tools listed in [README.md](./README.md).
* **Out of Scope:**
  * End-of-Life (EOL) product versions no longer receiving security maintenance.
  * Denial-of-Service attacks against GBase public corporate websites or non-product infrastructure.
  * Automated scanner noise without demonstrated security impact or reproducibility.
