# Microfinance Platform Security Assessment & Hardening

**Intern:** Amaan Jahangir  
**Client:** Ezitech  
**Field:** Cyber Security  
**Project:** Microfinance Platform Security Assessment & Hardening

## Overview

This project is a security assessment of a fictional microfinance platform created in an isolated virtual lab. The objective is to assess application security, harden a Linux server, document vulnerabilities, and provide remediation recommendations.

## Project Tasks

- [x] Task 1 — Define Scope and Build the Lab Environment
- [x] Task 2 — Harden the Linux Server and Prove It
- [ ] Task 3 — Assess Authentication and Session Handling
- [ ] Task 4 — Test Authorisation and Input Handling
- [ ] Task 5 — Compile Findings and Handover Package

## Lab Environment

- VirtualBox
- Ubuntu Linux
- Nginx
- Python Flask
- Static IP address
- Simulated microfinance web application

## Scope & Authorization

All testing will be performed exclusively against a fictional application hosted on a virtual machine owned and controlled by the assessor.

See [`docs/scope-and-authorization.md`](docs/scope-and-authorization.md) for the complete scope, authorization statement, allowed activities, and restrictions.

## Task 1 – Lab Environment Setup

### Environment
- **Virtualization:** Oracle VirtualBox
- **Operating System:** Ubuntu Server 24.04 LTS
- **Web Server:** Nginx
- **Application Framework:** Python Flask
- **Network:** NAT and Host-Only Adapter
- **Static IP:** `192.168.56.10`

### Lab Setup
A dedicated Ubuntu virtual machine was created to host the fictional microfinance platform. A host-only network was configured to allow communication between the Windows host and the virtual machine.

Nginx was installed and configured as a reverse proxy to the Flask application running locally on port 5000.

### Application Features
- Login page with demo authentication.
- Protected borrower profile page.
- Logout functionality.
- Fake borrower information for testing purposes.

### Demo Credentials
- Username: `admin`
- Password: `demo123`

These credentials are for the isolated lab application only.

### Evidence
Screenshots of the lab environment, login page, borrower profile, network configuration, Nginx status, and VirtualBox snapshot are available in the `evidence/Task1/` folder.

### Snapshot
A VirtualBox snapshot named `pre-assessment` was created before beginning security assessment and hardening activities.

## Task 2 — Linux Server Hardening

### Objective
Harden an Ubuntu Linux server by securing SSH access, configuring a firewall, auditing services, and testing blocked network access.

### Security Measures Implemented
- SSH public-key authentication configured.
- Password-based SSH login disabled.
- Root SSH login disabled.
- UFW firewall enabled.
- Incoming connections denied by default.
- SSH (port 22) and HTTP (port 80) allowed.
- Firewall block testing performed on port 2222.
- Firewall logs inspected to confirm blocked traffic.
- Running services and listening ports audited.
- FTP and Telnet service units checked.

### Files
- `docs/linux-hardening-report.md` — Assessment findings and results.
- `docs/secure-server-hardening-checklist.md` — Security checklist.
- `evidence/Task2-Linux-Server-Hardening/` — Screenshots of testing and configuration.

### Result
The Ubuntu server was hardened with secure SSH configuration and firewall rules. A connection attempt to TCP port 2222 was blocked and recorded by UFW, confirming the firewall's filtering behavior.

### Tools
- Ubuntu Linux
- OpenSSH
- UFW
- Nginx
- Windows PowerShell
- `ss`
- `systemctl`
- `journalctl` / UFW logs
- `Test-NetConnection`

### Safety
This assessment is performed on a self-created fictional application in an isolated lab environment. No real customer information or production systems are involved.

## Task 3 — Authentication and Session Handling

Tested login behavior, session-cookie attributes, logout, and replay of a previously issued session cookie using Burp Suite Community Edition against the local fictional application.

### Findings
- A previously issued session cookie was accepted when replayed against `/profile` after logout.
- The session cookie included `HttpOnly` but did not include `Secure` or `SameSite` in the captured response.

### Evidence and report
- Report: `docs/authentication-session-report.md`
- Screenshots: `evidence/Task3/`

The report includes the observed requests and responses, impact, recommendations, and retesting steps. Sensitive cookie values and profile details are redacted from public evidence.

### Task 4 — Authorization and Input Handling

Tested object-level authorisation using a second test account, and tested the login form's input handling for SQL injection, using Burp Suite Community Edition against the local fictional application.

### Findings
**IDOR:** The /borrower/<borrower_id> endpoint checked that a session was logged in, but did not check that the session's account was authorized to view the requested borrower ID. The testuser account was able to retrieve the admin account's borrower record by changing the ID in the URL.
**SQL Injection:** The login route built its database query by concatenating user input directly into the SQL statement. Submitting ' OR '1'='1 as the password bypassed authentication and logged in without a valid password.

### Evidence and report
- Report: `docs/authorization-input-handling-report.md`
- Screenshots: `evidence/Task4/`

The report includes the exact observed requests and responses for both findings, impact, remediation recommendations, and retesting steps. Session-cookie values are redacted from public evidence.

## Disclaimer

This project is conducted for educational and defensive cybersecurity purposes. No real financial platform, customer information, or production infrastructure is involved.
