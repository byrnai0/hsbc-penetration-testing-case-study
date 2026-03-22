# Penetration Testing Case Study – HSBC (Simulated)

## Overview

This project simulates a penetration testing assessment of critical banking systems inspired by HSBC. The objective is to identify vulnerabilities, analyze their impact, and propose effective remediation strategies using industry-standard methodologies.

The project combines both theoretical understanding and practical demonstrations using tools such as Nmap, Wireshark, and Burp Suite.

---

## Objectives

- Identify potential vulnerabilities in banking systems
- Simulate real-world cyberattack scenarios
- Analyze security risks and their impact
- Recommend actionable remediation strategies

---

## Scope

Since real HSBC systems are not accessible, a controlled environment was used to simulate:

- Web-based login system
- Local web server (port 8080)
- Network traffic (loopback interface)
- HTTP request/response flow

---

## Tools Used

- **Nmap** – Network scanning and service detection  
- **Wireshark** – Network traffic analysis  
- **Burp Suite** – Web request interception and manipulation  

---

## Methodology (OWASP-Based)

1. Reconnaissance  
2. Scanning & Enumeration  
3. Vulnerability Analysis  
4. Exploitation (Simulated)  
5. Reporting & Remediation  

---

## Practical Work

### Network Scanning
- Identified open port (8080) using Nmap  
- Detected HTTP service running locally  
- Observed directory listing enabled  

### Traffic Analysis
- Captured HTTP packets using Wireshark  
- Analyzed client-server communication  
- Demonstrated risks of unencrypted traffic  

### Web Application Testing
- Intercepted HTTP requests using Burp Suite  
- Modified request paths and headers  
- Observed server responses  

### Vulnerability Demonstration
- Built a simulated login system  
- Demonstrated authentication bypass using injection payload  
- Showed impact of weak input validation  

---

## Key Findings

- Open port exposing HTTP service  
- Directory listing enabled (information disclosure risk)  
- Weak input validation leading to authentication bypass  

---

## Risk Impact

- Unauthorized access  
- Exposure of sensitive data  
- Increased attack surface  
- Potential financial and reputational damage  

---

## Remediation Strategies

- Implement strong input validation  
- Disable directory listing  
- Enforce multi-factor authentication (MFA)  
- Use encryption for data transmission  
- Conduct regular security testing  