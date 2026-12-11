# CS-305 Software Security: Portfolio

**Student:** Rolfe H. Green  
**School:** Southern New Hampshire University, Computer Science Department  
**Course:** CS-305 Software Security  

## What's in this repository

- **Green_Rolfe_CS305_Project_Two_Report.docx**: My Practices for Secure Software Report for Artemis Financial, which documents the SHA-256 checksum, the self-signed certificate, HTTPS on port 8443, the dependency check, and my manual code review.

## Reflection

**Briefly summarize your client, Artemis Financial, and its software requirements. Who was the client? What issue did the company want you to address?**

Artemis Financial is a consulting company that develops individualized financial plans for its customers, covering savings, retirement, investments, and insurance. It handles sensitive financial and personal data that must stay confidential and available only to authorized parties. The company wanted its RESTful API protected against threats such as ransomware, phishing, supply-chain attacks through third-party libraries, and exploitation of unpatched dependencies, while still supporting business growth. In Project Two, the work focused on adding integrity checks and secure communications to its application.

**What did you do well when you found your client's software security vulnerabilities? Why is it important to code securely? What value does software security add to a company's overall well-being?**

In Project One I reviewed the code by hand and ran a static scan with the OWASP Dependency-Check Maven plugin (version 13.0.0). The manual review found an outdated Spring Boot parent (2.2.4.RELEASE), an outdated Bouncy Castle cryptographic provider (bcprov-jdk15on 1.46), SnakeYAML 1.25, and embedded Tomcat 9.0.30. It also found no visible input validation, authentication, rate limiting, security headers, or CORS configuration. The scan found 11 vulnerable dependencies and 252 vulnerabilities, several marked as known exploited, including Spring4Shell (CVE-2022-22965). I prioritized the fixes by severity and wrote remediation steps for both the library upgrades and the code review findings. Coding securely matters because it reduces the risk of unauthorized access, financial data manipulation, information theft, and operational disruption. For a financial company, that protects the confidentiality, integrity, and availability of client information and keeps the trust the business depends on.

**Which part of the vulnerability assessment was challenging or helpful to you?**

The most helpful part was how directly it applied to my own computers. Learning to scan for known vulnerabilities and to recognize when software is no longer supported helped me write my own antivirus software for my older Ubuntu 18.04 (Bionic Beaver) computer. The dependency-check report was also helpful, because it showed how much risk came from third-party libraries rather than from my own code. It taught me to read results carefully. In Project Two the scan reported 14 vulnerable dependencies and 254 vulnerability findings, and I noted that these are reported findings, not proof of 254 distinct exploitable flaws. The challenging part was learning that the manual review findings, such as missing input validation and authentication, could not be fixed by upgrading libraries alone and needed their own code and configuration steps.

**How did you increase layers of security? In the future, what would you use to assess vulnerabilities and decide which mitigation techniques to use?**

In Project Two I added a /hash route that uses Java's MessageDigest to generate a SHA-256 checksum, so changes to the data can be detected. I generated and exported a self-signed certificate and configured the application to use HTTPS on localhost:8443. I then ran OWASP Dependency-Check and a manual code review. The certificate and the browser's "Not secure" warning showed that the self-signed certificate is not trusted, so a production service needs a trusted certificate. In the future, I would combine manual code review with dependency scanning, validate the findings, prioritize critical and high-severity items, and rescan after each controlled change.

**How did you make certain the code and software application were functional and secure? After refactoring the code, how did you check to see whether you introduced new vulnerabilities?**

I confirmed that the Maven build reported BUILD SUCCESS and that the Eclipse console showed the application starting on port 8443. The browser loaded https://localhost:8443/hash and displayed the data string, the cipher name SHA-256, and the 64-character hexadecimal checksum. My manual review focused on the MessageDigest SHA-256 code and its conversion to hexadecimal. After refactoring, I ran the dependency check again. It still reported findings, but I added no new libraries, so no new known vulnerabilities were introduced; all 254 findings come from the starter project's libraries.

**What resources, tools, or coding practices did you use that might be helpful in future assignments or tasks?**

I used Eclipse, Maven, Java's MessageDigest class, and the OWASP Dependency-Check Maven plugin. I also relied on NIST publications such as the Secure Hash Standard (FIPS 180-4). The practices I would carry forward are choosing a NIST-approved algorithm, using established Java cryptographic libraries instead of designing my own, using HTTPS, protecting key storage, applying least-privilege access, keeping dependencies updated, and repeating functional and vulnerability testing after changes.

**Employers sometimes ask for examples of work that you have successfully completed to show your skills, knowledge, and experience. What might you show future employers from this assignment?**

I could show this Practices for Secure Software Report. It shows that I can add a SHA-256 checksum to a Java Spring Boot application, generate a certificate, configure HTTPS, run a dependency check, and review code by hand. It also shows that I can read scan results honestly, point out what is still unresolved, and recommend next steps for the client.

## AI usage acknowledgment

I used AI tools (Grok and ChatGPT) to help review the assignments, talk through the work, and draft this README. I did the assessment, configured and tested the code myself, and the findings come from my own Project One and Project Two reports.
