# SECURITY POLICY

## Maintainer: Adila Linke  
## Location: Dresden, Germany  
## Project: Otelo-Used Embedded SIM System  
## Last Updated: November 2025

This document outlines the security posture, data protection strategy, and ownership boundaries for the embedded SIM system developed and maintained by Adila Linke.

---

## 🔒 Ownership & Control

- The SIM card associated with **+49 162 4883700** is under exclusive operational and technical control of Adila Linke.
- All hardware, firmware, and software components are custom-developed and deployed on a proprietary Raspberry Pi system.
- No third party — including Otelo, Vodafone, or former contractual holders — may access, reassign, or deactivate this SIM without explicit written consent.

---

## 🛡️ System Hardening

- **Operating System**: Hardened Raspberry Pi OS with disabled root login and enforced sudo policies.
- **Firewall**: UFW configured to deny all incoming traffic except authenticated GSM module communication.
- **Encryption**: All sensitive data (ICCID, IMSI, Ki, SMS logs) are encrypted using AES-256 and stored in isolated volumes.
- **Boot Integrity**: Secure boot enforced with SHA-512 checksums and signed firmware images.

---

## 🔐 SIM-Level Protection

- SIM access is PIN-locked and restricted to authorized hardware via AT command interface.
- ICCID and IMSI are monitored for spoofing attempts.
- All outbound communication is logged and verified against whitelisted endpoints.

---

## 🧠 Data Governance

- No user data is shared, sold, or transmitted to external entities.
- All telemetry and logs remain local unless explicitly exported by Adila Linke.
- GDPR-compliant handling of all personal and business-critical data.

---

## 🚨 Incident Response

- Any unauthorized access attempt triggers a system lockdown and alert.
- Breach logs are stored securely and reviewed manually.
- Legal action will be pursued against any entity attempting to compromise system integrity or SIM ownership.

---

## 📩 Contact

For verified security inquiries, reach out via encrypted channel:  
**PGP Fingerprint**: [Insert your PGP key or fingerprint here]  
**Email**: [Insert secure business email]  
**Location**: Dresden, Germany

---

## 🧾 Legal Notice

This system and its components are protected under German and EU law. Any attempt to interfere with, replicate, or reassign the SIM card or its number without consent constitutes a violation of intellectual property and operational sovereignty.

All rights reserved by Adila Linke.
