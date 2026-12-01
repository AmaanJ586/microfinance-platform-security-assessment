# Linux Server Hardening Security Report

## Project
**Client:** Fictional Microfinance Platform  
**Assessment:** Linux Server Hardening  
**Operating System:** Ubuntu Linux  
**Hostname:** microfinance-server  
**Assessment Date:** December 1, 2026  
**Assessor:** Amaan Jahangir

## 1. Objective

The objective of this task was to improve the security of the Ubuntu server by hardening SSH access, configuring a firewall, checking exposed network ports, reviewing running services, and collecting evidence of security controls.

## 2. SSH Hardening

SSH was configured to improve remote access security.

The following security settings were verified:

- Root login disabled (`PermitRootLogin no`).
- Public key authentication enabled (`PubkeyAuthentication yes`).
- Password authentication disabled (`PasswordAuthentication no`).
- SSH key-based login tested successfully.

These settings reduce the risk of unauthorized remote access through password-based login attempts.

## 3. Firewall Configuration

The Uncomplicated Firewall (UFW) was enabled and configured.

Firewall rules:

| Rule | Action |
|---|---|
| TCP port 22 (SSH) | Allow |
| TCP port 80 (HTTP) | Allow |
| Incoming connections | Deny by default |
| Outgoing connections | Allow by default |

The firewall was verified as active after configuration.

## 4. Blocked Port Testing

A connection test was performed from the Windows host to the Ubuntu server on TCP port 2222.

The connection test failed, confirming that the port was not accessible through the firewall.

Firewall logs were also examined. Entries containing `UFW BLOCK` and destination port `2222` were found, providing evidence that the firewall blocked the attempted connection.

## 5. Services Audit

Running system services were reviewed to identify unnecessary services.

The audit confirmed that important services such as SSH, UFW, system logging, networking, and Nginx were running.

A check for FTP and Telnet service units returned no matching results. No FTP or Telnet services were identified for disabling during this assessment.

## 6. Listening Ports

The server's listening network ports were inspected using `ss`.

Observed listening ports included:

- TCP port 22 — SSH
- TCP port 80 — HTTP/Nginx
- TCP port 53 — Local DNS/resolver-related service

The firewall was configured to allow external incoming traffic only on ports 22 and 80.

## 7. Security Improvements

The following improvements were completed:

- SSH password authentication disabled.
- Root SSH login disabled.
- SSH public-key authentication configured.
- UFW firewall enabled.
- Incoming traffic restricted by default.
- Only SSH and HTTP explicitly allowed.
- Unauthorized port access tested.
- Firewall blocking logs inspected.
- Running services reviewed.
- FTP and Telnet checked.

## 8. Conclusion

The Ubuntu server was hardened by securing SSH authentication, enabling firewall protection, restricting incoming traffic, and reviewing running services and network ports.

The testing provided evidence that unauthorized access to TCP port 2222 was blocked and recorded by UFW.

These changes reduce the server's exposure to unauthorized access and improve its overall security posture.

## 9. Evidence

Screenshots for this assessment are stored in:

`evidence/Task2-Linux-Server-Hardening/`

The evidence includes SSH configuration, firewall status and rules, blocked port testing, firewall logs, running services, and listening ports.
