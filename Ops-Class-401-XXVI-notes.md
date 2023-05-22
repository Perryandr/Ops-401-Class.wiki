# Cyber Threat Analyst

## What is the job?
A Cyber threat analyst is an information security professional who leverages skills and expertise of network engineering to mitigate and avoid cyberattacks on the organization or its employees. They identify vulnerabilities and conduct digital forensics and threat modeling to monitor and tackle threats against organizational infrastructure. 

Cyber threat analysts apply analytical skills and technical expertise to defend against threats posed by cyber actors. They keep a constant tab on threats and consistently monitor networks to identify any security breaches or possible vulnerabilities.

Cyber threat analysts, also known as Cyber intelligence analysts, play a vital role in keeping the enterprise’s sensitive and proprietary information secure. They work across departments and functions to identify and correct flaws in an organization’s security systems, programs, and solutions; and recommend specific measures to improve the overall security posture of an organization.



## Dealing with PowerShell-Based Malware and Attacks


### What is powershell?
PowerShell is a scripting language and a command-line shell based on .NET classes that helps system administrators automate tasks in managing operating systems.

PowerShell enables faster and improved access to the underlying operating system (such as the registry and certificate store), allowing users and administrators to manage more functions of a system locally as well as remotely. It is also open-sourced and includes a fully developed scripting language. Beyond Windows, PowerShell also supports other platforms such as Linux and macOS.
 
PowerShell interaction occurs through cmdlets, which are commands that enable actions on .NET objects, in turn allowing users direct access to the entire system. While many official cmdlets already exist, any missing required functionality can still be added to by writing new ones that interface with the desired .NET objects.

### Why do hackers use PowerShell to attack?
Virus-infected files and malicious trojans are established malware types, and developers have various defensive detection and mitigation techniques to defend against them. Browsers verify downloaded files; applications need approved permissions before installation; and security software can scan files to be written, read, and/or executed to check for known signatures. Even malware delivered via Microsoft Office macros are obstructed by default settings that no longer allow automatic execution.

Attackers can use fileless malware to get around these safeguards by injecting payloads into running applications or by utilizing scripting. PowerShell is an ideal channel for delivering these attacks because of its wide deployment and access to all parts of a host via the .NET framework. Additionally, it is easy to develop scripts applicable for payload delivery, and because PowerShell is a trusted application, it will almost always be allowed to execute scripts with impunity.


### Mitigation and best practices

With administrators busy securing and maintaining all systems running onsite and remotely, the addition of fileless threats can be overwhelming for manual security operations and inexperienced personnel. But being able to track its activities, finding the deobfuscated events and payloads, monitoring, and getting used to their behaviors are skills that can be learned and developed.







### Class Questions

- 1. You just got a new job as a Cyber Threat Analyst, how would you explain your role to a family member?

It is my job to learn what the bad people are doing, how they are doing it, and to make sure we are ready to prevent and counter any attacks made against us.


- 2. Explain what makes PowerShell such an effective attack vector.

It provides cyber criminals and adversarial groups with a large attack surface. It also allows for fileless threats to be carried out. It also has powerful access to system resources and API's. Essentially it is a direct bridge to the core of the computer and the OS.

- 3. What are two things you can do to mitigate attacks that leverage PowerShell?

- Set restrictive execution policies such as preventing USB files from activating.
- Be controlling on what PowerShell is allowed to do and what applications have execute authority.





