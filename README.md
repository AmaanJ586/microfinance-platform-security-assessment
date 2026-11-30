# Microfinance Platform Security Assessment & Hardening

**Intern:** Amaan Jahangir  
**Client:** Ezitech  
**Field:** Cyber Security  
**Project:** Microfinance Platform Security Assessment & Hardening

## Overview

This project is a security assessment of a fictional microfinance platform created in an isolated virtual lab. The objective is to assess application security, harden a Linux server, document vulnerabilities, and provide remediation recommendations.

## Project Tasks

- [x] Task 1 — Define Scope and Build the Lab Environment
- [ ] Task 2 — Harden the Linux Server and Prove It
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
Screenshots of the lab environment, login page, borrower profile, network configuration, Nginx status, and VirtualBox snapshot are available in the `evidence/` folder.

### Snapshot
A VirtualBox snapshot named `pre-assessment` was created before beginning security assessment and hardening activities.

### Safety
This assessment is performed on a self-created fictional application in an isolated lab environment. No real customer information or production systems are involved.

## Disclaimer

This project is conducted for educational and defensive cybersecurity purposes. No real financial platform, customer information, or production infrastructure is involved.
