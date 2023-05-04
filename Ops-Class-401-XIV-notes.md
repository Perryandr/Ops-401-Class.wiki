# IDS - Intrusion Detection Systems: Pros and Cons
## What is an IDS?
Think of a fire alarm or smoke detector, it passively sits there until it smells smoke. Then it annoys the crap out of us, letting us know of the potential dangers. IDS is the exact same thing but for computers and networks. It is great for alerting you if someone or something is trying to do unwanted activity on your network. When it detects something, it notifies the system administrator.

An IDS is a visibility tool that sits off to the side of the network and monitors traffic. It consists of a management console and sensors. When the sensors encounter something that matches up to a previously detected attack signature, they report the activity to the console. An IDS can notify security personnel of infections, spyware or key loggers, as well as accidental information leakage, security policy violations, unauthorized clients and servers, and even configuration errors.


### (IPS) Intrusion Prevention Systems
Similar to an IDS, except they can block potential threats as well. They do not need the security admin to be involved to act. Although, if improperly configured, it can block authorized or legitimate traffic as well. It is basically a double edged sword.


### Pros of Network Intrusion Detection Systems:
They Can Be Tuned to Specific Content in Network Packets

Firewalls may be able to show you the ports and IP addresses that are used between two hosts, but in addition a NIDS can be tuned to show you the specific content within the packets. This can be used to for uncovering intrusions such as exploitation attacks or compromised endpoint devices that are part of a botnet.
They Can Look at Data in the Context of the Protocol

When an NIDS performs protocol analysis, it looks at the TCP and UDP payloads. The sensors can detect suspicious activity because they know how the protocols should be functioning.
They Can Qualify and Quantify Attacks

An IDS analyzes the amount and types of attacks. This information can be used to change your security systems or implement new controls that are more effective. It can also be analyzed to identify bugs or network device configuration problems. The metrics can then be used for future risk assessments.
They Make It Easier to Keep Up With Regulation

Because an IDS gives you greater visibility across your network, they make it easier to meet security regulations. You can also use your IDS logs as part of the documentation to meet certain requirements.
They Can Boost Efficiency

Because IDS sensors can detect network devices and hosts, they can inspect the data within the network packets and identify the services or operating systems that are being utilized. This saves a lot of time when compared to doing it manually. An IDS can also automate hardware inventories, further reducing labor. These improved efficiencies can help to reduce an organization’s staff costs and offset the cost of implementing the IDS.


### Cons of Network Intrusion Detection Systems:
They Will Not Prevent Incidents By Themselves

An IDS does not block or prevent attacks, they merely help to uncover them. Because of this, an IDS needs to be part of a comprehensive plan that includes other security measures and staff who know how to react appropriately.
An Experienced Engineer Is Needed to Administer Them

An IDS is immensely helpful for monitoring the network, but their usefulness all depends on what you do with the information that they give you. Because detection tools don’t block or resolve potential issues, they are ineffective at adding a layer of security unless you have the right personnel and policy to administer them and act on any threats.
They Do Not Process Encrypted Packets

An IDS cannot see into encrypted packets, so intruders can use them to slip into the network. An IDS will not register these intrusions until they are deeper into the network, which leaves your systems vulnerable until the intrusion is discovered. This is a huge concern as encryption is becoming more prevalent to keep our data secure.
IP Packets Can Still Be Faked

The information from an IP packet is read by an IDS, but the network address can still be spoofed. If an attacker is using a fake address, it makes the threat more difficult to detect and assess.
False Positives Are Frequent

One significant issue with an IDS is that they regularly alert you to false positives. In many cases false positives are more frequent than actual threats. An IDS can be tuned to reduce the number of false positives, however your engineers will still have to spend time responding to them. If they don’t take care to monitor the false positives, real attacks can slip through or be ignored.



### Class Questions

- 1. List 2 differences between a firewall and an IDS?

Firewalls are designed to keep stuff out. Like a guard post and fence for a military base. Its a type of fortification with a checkpoint to see if you can come in. IDS would be the people on post patrolling and responding in case of a breach or incident in progress. 

- 2. Under what circumstances would you choose a network-based IDS over a host-based IDS? 

A network-based IDS is designed to monitor network traffic and identify malicious activity based on signatures or behavioral anomalies. A NIDS is typically installed at a strategic point in the network, such as a router or firewall, and can monitor all traffic passing through that point. It just really depends on where you want to have this monitor your network. 

- 3. Name 3 major drawbacks of a NIDS.

1 - False positives are a constant trigger. 
2 - It watched monitored network segments. If encrypted data comes through, its like sneaking in its blind spot.
3- It cannot read encrypted data. If a virus is encrypted, then it cannot warn us of it.
