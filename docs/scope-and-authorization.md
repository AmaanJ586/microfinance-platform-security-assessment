# Security Assessment Scope & Authorization

## Project
**Microfinance Platform Security Assessment & Hardening**

**Client:** Ezitech  
**Assessor:** Amaan Jahangir  
**Assessment Type:** Authorized security assessment of a simulated application  
**Date:** November 2026

## 1. Purpose

The purpose of this assessment is to identify security weaknesses in a fictional microfinance platform and demonstrate practical security hardening techniques. The assessment will help develop security recommendations for protecting borrower information and application functionality.

## 2. Target System

The target is a self-created, fictional microfinance web application running inside an isolated Ubuntu virtual machine using VirtualBox.

The simulated application will include:
- A login page
- A borrower profile page
- Simulated borrower information (no real customer data)
- A web server accessible on the lab network

## 3. Authorization

Testing is authorized only against the virtual machine and application created and controlled by the assessor for this internship project.

This authorization does not extend to Ezitech's production systems, third-party systems, public websites, or any real financial platform.

## 4. Allowed Activities

The following activities are permitted within the isolated lab:

- Configuration and security assessment of the Ubuntu VM
- Reviewing Linux services, permissions, and security settings
- Testing the simulated application's authentication and session handling
- Testing access control and input validation
- Reviewing web server configuration
- Performing basic security checks against the lab application
- Applying security hardening and documenting improvements
- Capturing screenshots and evidence for the assessment report

## 5. Out-of-Scope Activities

The following activities are prohibited:

- Testing real Ezitech infrastructure or production applications
- Testing systems belonging to other people or organizations
- Using real borrower, financial, or personal information
- Denial-of-service or destructive testing
- Attacking external systems or networks
- Accessing data outside the simulated environment
- Any testing without explicit authorization

## 6. Lab Environment

The assessment environment will consist of:

- VirtualBox
- Ubuntu Linux virtual machine
- Static IP address assigned to the lab VM
- Nginx web server
- Python Flask simulated application
- Local, isolated testing environment

## 7. Rules of Engagement

All assessment activities must remain within the authorized virtual machine. The assessor will maintain documentation, capture relevant evidence, and restore the environment from a snapshot if required.

Testing will be conducted for educational and defensive security purposes.

## 8. Expected Deliverables

- Scope and authorization document
- Configured lab environment
- Linux hardening documentation
- Security assessment findings
- Remediation recommendations
- Evidence screenshots
- Final handover documentation

**Authorization Statement:** This project is a controlled educational simulation. The assessor owns and controls the testing environment and is authorized to perform security testing only within the defined scope.

