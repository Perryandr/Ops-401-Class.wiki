# Cross-Site Scripting
## What is it?
Cross-site scripting (also known as XSS) is a web security vulnerability that allows an attacker to compromise the interactions that users have with a vulnerable application. It allows an attacker to circumvent the same origin policy, which is designed to segregate different websites from each other. Cross-site scripting vulnerabilities normally allow an attacker to masquerade as a victim user, to carry out any actions that the user is able to perform, and to access any of the user's data. If the victim user has privileged access within the application, then the attacker might be able to gain full control over all of the application's functionality and data. 

### How does it work? 
Cross-site scripting works by manipulating a vulnerable web site so that it returns malicious JavaScript to users. When the malicious code executes inside a victim's browser, the attacker can fully compromise their interaction with the application. 

### Types of XSS attacks
- Reflected XSS: Where the malicious script comes from the current HTTP request.
- Stored XSS: Where the malicious script comes from the website's database.
- DOM-based XSS: Where the vulnerability exists in client-side code rather than server-side code.





### Class Questions

1. Explain how a cross-site scripting attack works in non-technical terms.


Cross-site scripting (XSS) is a type of cyber attack that targets websites or web applications. Imagine you're visiting a website, and this website allows users to submit comments or input information. The attacker turns the website into a contagious page which can continue infecting other machines.


2. What are the three types of XSS attacks?

- Stored XSS: In this type, the malicious code is permanently stored on the targeted website. It typically occurs when a website allows users to submit input that is later displayed on the site without proper sanitization or validation. Whenever other users access the page where the malicious code is stored, their browsers execute it.

- Reflected XSS: This type involves the attacker injecting malicious code into a URL or a form on the website. When a victim clicks on a manipulated link or submits a form with the injected code, the website reflects the code back to the victim's browser, which then executes it.

- DOM-based XSS: This type of attack targets the Document Object Model (DOM), which represents the structure of a webpage. The attacker manipulates the DOM using JavaScript code, causing the webpage to behave unexpectedly and potentially executing malicious actions.


3. If an attacker successfully exploits a XSS vulnerability, what malicious actions would they be able to perform?

Their virus or malware becomes part of the website's content. In essence, it becomes a part of which the website can spread to other machines. What all things could go wrong truly depends on what the attacker wrote into the code.


4. What are some security controls that can be implemented to prevent XSS attacks?

- Input validation and output encoding.
- Content security policy, aka CSP.
- Web application Firewalls.
- Regular security updates.
- Educating developers and users.