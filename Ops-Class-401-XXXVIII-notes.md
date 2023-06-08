# Burp Suite
## What is it?
Burp Suite is a suite of tools from PortSwigger designed to aid in the penetration testing of web applications over both HTTP and HTTPS. he primary tool is a proxy designed to allow the analysis and editing of web traffic.

### What are some features of its abilities?
The proxy can intercept web requests and responses and read and edit them in real-time before they reach their respective destinations. Versions are available for Windows, MacOS, and Linux, along with a JAR file.

The proxy itself allows you to configure which domains have their web traffic intercepted and what sort of traffic is shown. For example, intercepting web requests is helpful as you can edit them to test how the website reacts to unusual requests, however intercepting the responses as there’s no real point in editing them.

Many of the tools included in Burp Suite are designed to integrate with the main proxy and can have requests imported to them. Intruder allows you to import a request and then configure arrange of payloads to attempt and can then run through them automatically. Repeater allows you to import a web request and then make manual modifications to it and see the response side by side allowing you to make minor adjustments to attempted exploits and easily see if it’s working. 






### Class Questions

1. Explain how Burp Suite allows us to analyze web application traffic.
It allows us to

- Proxy server between client and target web application.
- Intercept and modify requests.
- Deploy web spiders and scan the websites or internet itself.
- The use of the repeater tool to manually modify and resent requests.


2. What does the Repeater tool allow us to do with requests?

The Repeater tool to modify parameters, headers, or other elements of the request to test the target application for vulnerabilities. For example, they can manipulate input parameters to perform SQL injection or XSS attacks.


3. Why might this be a useful tool for an attacker?

The Repeater tool is particularly useful for both security professionals and attackers due to its flexibility and control over individual requests. 

- Request modification
- testing attack payloads
- Analyzing application behavior
- Bypassing security measures
