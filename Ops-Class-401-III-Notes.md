# Cyber Risk Analysis and Management

### What is risk?
Risk is exposing ourselves to danger or misfortune. It comes in many varying degrees.
Risk is an element that is in every decision we make every day. It is in the basics from driving around town to sports, even what foods we eat and how much. We manage and mitigate these risks everyday, its the only way we can go about our lives.


As we take more steps to reduce risk, we make our activities more inconvenient and bothersome. Sometimes, this is the better alternative. 


## CISSP Domain 1: Security and risk management

Key elements to understand for risk management include are:

* Understand, adhere to and promote professional ethics
* Understand and apply security concepts
* Evaluate and apply security governance principles
* Determine compliance and other requirements
* Understand legal and regulatory issues that pertain to information security in a holistic context
* Understand requirements for investigation types (i.e., administrative, criminal, civil, regulatory, industry standards)
* Develop, document, and implement security policy, standards, procedures and guidelines
* Identify, analyze and prioritize Business Continuity (BC) requirements
* Contribute to and enforce personnel security policies and procedures
* Understand and apply risk management concepts
* Understand and apply threat modeling concepts and methodologies
* Apply Supply Chain Risk Management (SCRM) concepts
* Establish and maintain a security awareness, education and training program

Goals of a security model include:
* Having controls in place to support the mission of the organization.
* All the decisions should be based on the risk tolerance of the organization.

### Strategy leads to tactics, tactics lead to operations

Then, the strategic goals may refer to having all domains centrally administered and implementing VPNs and RADIUS servers to provide a highly secure environment that provides a good amount of assurance to the management and employees.

A security model has different layers, but it also has different types of goals to accomplish in different time frames.

* Operational goals: Daily goals, or operational goals, focus on productivity and task-oriented activities to ensure the company’s functionality in a smooth and predictable manner. Operational goals may include patching computers as needed, supporting users, updating anti-virus signatures, and maintaining the overall network on a daily basis.
* Tactical goals: Corresponding mid-term goals, or tactical goals, could involve moving computers into domains, installing firewalls and segregating the network by creating a demilitarized zone. Other tactical goals could include integrating all workstations and resources into one domain so more central control can be achieved.
* Strategic goals: A long-term goal, or strategic goal, may involve moving all the branches from dedicated communication lines to frame relay, implementing IPSec virtual private networks (VPNs) for all remote users instead of dial-up entry, and integrating wireless technology with the comprehensive security solutions and controls existing within the environment.


## CIA triad and Security Fundamentals

### Confidentiality - Prevent Unauthorized Disclosure
Confidentiality of information refers to protecting the information from disclosure to unauthorized parties.

Key areas for maintaining confidentiality:

* Social engineering: Training and awareness, defining separation of duties at the tactical level, enforcing policies and conducting vulnerability assessments
* Media reuse: Proper sanitization strategies
* Eavesdropping: Use of encryption and keeping sensitive information off the network with adequate access controls

### Integrity: Detect Modification of Information

The integrity of information denotes protecting sensitive information from being modified by unauthorized parties.

Key areas for maintaining confidentiality:

* Implement encryption using integrity-based algorithms
* Prevent intentional or malicious modification (message digest, MAC, digital signatures)

### Availability: Provide Timely and Reliable Access to Resources

Availability of information signifies ensuring that all the required or intended parties are able to access the information when needed.

Key areas for maintaining availability:

* Prevent single point of failure
* Comprehensive fault tolerance (data, hard drives, servers, network links, etc.)


## Best Practices to Support CIA Triad


- **Separation of duties**: Prevents any one person from becoming too powerful within an organization. This policy also provides singleness of focus. For instance, a network administrator who is concerned with providing users access to resources should never be the security administrator. This policy also helps prevent collusion as there are many individuals with discrete capabilities. Separation of duties is a preventative control.
- **Mandatory vacations**: Prevents an operator from having exclusive use of a system.  Periodically, that individual is forced to take a vacation and relegate control of the system to someone else. This policy is a detective control.
- **Job rotation**: Similar in purpose to mandatory vacations, but with the added benefit of cross-training employees.
- **Least privilege**: Allowing users to have only the required access to do their jobs.
- **Need to know**: In addition to clearance, users must also have a “need to know” to access classified data.
- **Dual control**: Requiring more than one user to perform a task.


## Best Practices to Support Risk Management


- Every decision starts with looking at risk.
- Determine the value of your assets.
- Evaluate and identify cost-effective solutions to reduce risk to an acceptable level (rarely can we eliminate risk).
- Keep in mind that safeguards are proactive and countermeasures are reactive.

The following definitions are crucial for risk management:

- **Asset**: Anything of value to the company
- **Vulnerability**: A weakness, the absence of a safeguard
- **Threat**: Things that could pose a risk to all or part of an asset
- **Threat agent**: The entity which carries out the attack
- **Exploit**: An instance of compromise
- **Risk**: The probability of a threat materializing
- **Controls**: Physical, administrative and technical protections (including both safeguards and countermeasures)

Multiple scenario-based use cases are evaluated in the CISSP exam, based on the following general sources of risk:

*  Weak, unpatched or non-existing anti-virus software
*  Disgruntled employees posing an internal threat
*  Poor physical security controls
*  Weak access controls
*  Lack of change management
*  Lack of formal processes for hardening systems
*  Poorly trained users and lack of awareness



### Class Questions


- Consider a bank ATM that allows users to access bank account balances. What measures can the ATM incorporate to cover the principles of the CIA triad?
The bank can ensure the ATM uses encryption when transmitting all data.
The ATM can have measures installed to prevent modifications to the bank accounts and the amounts inside. Using signatures can be a good start.
The bank can ensure the ATM is available at all times for customers to use.


- Name three best practices that support the CIA triad.
1- Every decision starts with looking at the risks associated.
2- Determine the value of your assets.
3- Evaluate and identify cost-effective solutions to reduce the risk to an acceptable level.


- What are the three stages of the risk management lifecycle? What is each stage’s main goal or objective?

Risk assessment - Identify all risks associated within given parameters. This step has to be constantly be reevaluated to ensure proper risk assessment is complete and accurate.
Risk analysis - Analyze all risks and their levels of threat.
Mitigating risk - Taking steps to reduce the risk levels to acceptable levels.



