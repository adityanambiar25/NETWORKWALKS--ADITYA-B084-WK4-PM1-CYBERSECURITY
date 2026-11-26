# Web Application Penetration Testing

**Done by:** Aditya Nambiar  
**Internship:** NETWORKWALKS, Week 4 Project

A practical web application security assessment carried out in the authorised NETWORKWALKS lab. The project involved reviewing the Mediroza General Hospital website, testing application security, examining protected PDF reports, and documenting the results.

## Overview

The aim of this project was to understand how a black-box penetration test is conducted and how security weaknesses can affect a web application. Within the approved scope, I explored the target, examined its authentication and access controls, and investigated the protection of files and sensitive information.

## Objectives

- Explore the target website and identify accessible entry points
- Review authentication behaviour and input handling
- Test access to restricted sections of the application
- Retrieve and examine the three assigned patient PDF lab reports
- Assess the encryption and password strength of the retrieved files
- Investigate the lab evidence for exposed staff salary and shareholder details
- Document findings, their impact, and suitable security recommendations

## Tools and Techniques

| Area | Details |
|---|---|
| Web application testing | Reviewed login behaviour and application responses |
| SQL Injection | Tested the lab-provided `admin'--` input to demonstrate an authentication weakness |
| Access control | Checked how restricted patient and administrative pages were protected |
| Network reconnaissance | Used security tools to gather and analyse information about the target |
| PDF password recovery | Examined file protection and tested password recovery methods |
| Browser developer tools | Inspected page behaviour and responses |
| Data analysis | Reviewed authorised lab files and evidence for sensitive information |

## What I Did

### 1. Initial Access and Web Testing

I explored the target website, identified its accessible areas, and examined how the login form handled user input. The assigned SQL Injection test helped demonstrate how unsafe query handling can affect authentication. I also reviewed access to restricted sections within the lab.

### 2. PDF Data Extraction

I retrieved the three patient-report PDFs provided in the exercise and examined their protection. I used suitable password-recovery techniques to test the files, adapting the approach where necessary, and verified access to the recovered contents.

### 3. Data Exposure Investigation

I reviewed the authorised lab files and related evidence to investigate the information exposure described in the project. This included looking for employee salary information and shareholder details, while treating any personal or confidential data carefully.

### 4. Penetration Testing Report

I organised the assessment findings into a report covering the testing scope and approach, observed vulnerabilities, supporting evidence, risk levels, and recommendations for improving the application's security.

## Concepts Covered

- Black-box web application penetration testing
- Reconnaissance and exposed entry points
- SQL Injection and input validation
- Authentication and authorization
- Access-control testing
- PDF encryption and password security
- Sensitive-data exposure
- Vulnerability assessment and reporting
- Security recommendations and remediation

## Key Takeaways

The project showed how weaknesses in input handling, authentication, access controls, and file protection can put application data at risk. It reinforced the importance of parameterized queries, server-side authorization checks, secure document handling, and strong password practices.

## Disclaimer

This project was conducted for educational purposes within the authorised NETWORKWALKS training environment. Testing was limited to the approved target and scope. No testing was performed against unrelated systems.

## Acknowledgements

Thanks to NETWORKWALKS and Waqas Karim (CCIE) for their guidance and support.
