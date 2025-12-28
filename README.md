# Task 7: Browser Extension Security Audit Report

## 1. Objective
To inspect installed browser extensions, identify potential security risks based on permissions, and remove or disable add-ons to reduce the attack surface.

## 2. Execution Details
* **Browser Used:** Firefox
* **Tool:** Native Extension Manager
* **Date:** 2025-12-28

## 3. Audit Process & Findings
I analyzed the installed extensions visible in the evidence screenshot and took specific actions to harden browser security.

### A. Installed Extensions Identified
1.  **Reconnaissance Tools:** *Wappalyzer*, *WhatRuns*, *BuiltWith*.
    * *Status:* **Keep**. Essential for web technology profiling.
2.  **Utility Tools:** *Cookie-Editor*.
    * *Status:* **Keep**. Required for session management testing.

### B. Audit Actions (Cleanup & Hardening)
I took the following actions on specific extensions that posed potential risks:

* **❌ REMOVED:** `Touch VPN`
    * **Reason:** Free VPN extensions are known to log user traffic and sell data to third parties. Removing this eliminates a significant privacy risk and a potential "Man-in-the-Middle" point for my browsing traffic.

* **⚠️ DISABLED:** `Buster: Captcha Solver`
    * **Reason:** This extension requires high-level permissions ("Read and change all data on websites") to function. I have **disabled** it to prevent it from having standing access to my browsing data. I will only enable it temporarily when facing a specific Captcha challenge, adhering to the principle of "Least Privilege."

### C. Security Check
* **Restart Check:** Browser restarted successfully. No performance degradation observed.
* **Permissions Review:** Verified that remaining active extensions (like *Wappalyzer*) operate within expected boundaries.

## 4. Evidence
*(Screenshot of the initial extension audit)*
![Extensions Audit] <img width="424" height="621" alt="image" src="https://github.com/user-attachments/assets/7053175a-65a8-4b7b-b463-4e042fd521f7" />

