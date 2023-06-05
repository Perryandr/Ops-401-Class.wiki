# Penetration testing with ZAP.
## What is it?


### Security Testing Basic Process

Software security testing is the process of assessing and testing a system to discover security risks and vulnerabilities of the system and its data. There is no universal terminology but for our purposes, we define assessments as the analysis and discovery of vulnerabilities without attempting to actually exploit those vulnerabilities. We define testing as the discovery and attempted exploitation of vulnerabilities.

Security testing is often broken out, somewhat arbitrarily, according to either the type of vulnerability being tested or the type of testing being done. A common breakout is:

- Vulnerability Assessment – The system is scanned and analyzed for security issues.
- Penetration Testing – The system undergoes analysis and attack from simulated malicious attackers.
- Runtime Testing – The system undergoes analysis and security testing from an end-user.
- Code Review – The system code undergoes a detailed review and analysis looking specifically for security vulnerabilities.

Note that risk assessment, which is commonly listed as part of security testing, is not included in this list. That is because a risk assessment is not actually a test but rather the analysis of the perceived severity of different risks (software security, personnel security, hardware security, etc.) and any mitigation steps for those risks.


### Pentesting Process

Both manual and automated pentesting are used, often in conjunction, to test everything from servers, to networks, to devices, to endpoints. This document focuses on web application or web site pentesting.

Pentesting usually follows these stages:

- Explore: The tester attempts to learn about the system being tested. This includes trying to determine what software is in use, what endpoints exist, what patches are installed, etc. It also includes searching the site for hidden content, known vulnerabilities, and other indications of weakness.
- Attack: The tester attempts to exploit the known or suspected vulnerabilities to prove they exist.
- Report: The tester reports back the results of their testing, including the vulnerabilities, how they exploited them and how difficult the exploits were, and the severity of the exploitation.





### Class Questions. 

1. What are the three common stages of the Penetration Testing process and what tasks are performed at each one?

- Reconnaissance: In this stage, the pen tester gathers information about the target system or network. They try to understand the target's infrastructure, technology stack, potential vulnerabilities, and any other relevant details. This can involve activities like scanning network ports, researching the target organization, and gathering publicly available information.

- Exploitation: Once the reconnaissance phase is complete, the pen tester proceeds to exploit the identified vulnerabilities. They attempt to gain unauthorized access or control over the target system or network. This involves using various tools, techniques, and attack vectors to exploit the weaknesses discovered during the reconnaissance phase. The goal is to simulate a real-world attack and determine the extent to which an attacker could compromise the target.

- Post-Exploitation: After successfully exploiting vulnerabilities, the pen tester focuses on maintaining access and conducting further activities to assess the potential impact of the compromise. They may attempt to escalate privileges, explore the target system or network, and extract sensitive information. The objective is to determine the extent of damage that an attacker could cause and provide recommendations for mitigating the identified vulnerabilities.



2.  Explain a “main-in-the-middle proxy” in non-technical terms.

Basic terms, man-in-the-middle is an attack where someone is listening in on traffic and conversation between two points. Someone is just eavesdropping in on a conversation.


3.  What are the 2 spiders available for use in ZAP?

- Traditional Spider: This spider is designed to crawl through a web application and discover all the available pages and functionality. It follows links and forms within the application, gathering information about its structure and content. The traditional spider is suited for comprehensive scanning of web applications, providing an overview of the application's attack surface.

- AJAX Spider: The AJAX Spider is specifically designed to handle applications that heavily rely on asynchronous JavaScript and XML (AJAX) for dynamic content and interactivity. It can interact with the application's JavaScript and simulate user actions, allowing it to crawl and identify pages that are not easily discoverable by traditional spiders. The AJAX Spider is best suited for scanning modern web applications that extensively use AJAX technologies.



4.  What situations are they best suited for?

Traditional is better for scanning static or moderately dynamic web apps.
AJAX spider is more effective on dynamic web applications. 