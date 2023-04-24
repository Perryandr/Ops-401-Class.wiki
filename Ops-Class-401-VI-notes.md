# Applying CIA Triad to Enterprise File Transfer

As one of the basic building blocks of information security, the CIA Triad is likewise a vital piece in establishing secure enterprise file transfers. In this post, we explain what the CIA Triad is and how you can apply it to your B2B data transfers.
The CIA Triad refers to three basic principles/objectives in information security, namely: confidentiality, integrity, and availability. It's been proven that, in order to establish a secure system, you need to achieve these three objectives. Let me explain each one first and why they are crucial to business file transfers.

### Confidentiality
In the context of information security, confidentiality refers to the principle of restricting access to or knowledge of certain pieces of information to certain individuals.There are several reasons for doing so.
Examples include:
- A company might not want competitors to know its trade secrets, key personnel salaries, list of customers, products in development, or sales and marketing plans
- A healthcare company wants to preserve personal information or a law firm might want to preserve attorney-client privilege. 
- Business deals in the works might want to be under wrap until they are finalized. 
- etc etc


Unfortunately, when two parties exchange information over a network, especially one as vulnerable as the Internet, the confidentiality of that information will always be at risk. If they want, attackers can steal secret information by either carrying out a man-in-the-middle attack to eavesdrop on a transmission or hack directly into a server. It is therefore imperative to establish countermeasures that can mitigate unauthorized access and disclosures. We'll talk about possible countermeasures later in this article.


### Integrity
The second member of the CIA triad, integrity (which means data integrity) pertains to the principle of preventing data from being tampered. Data integrity is particularly crucial in business transactions where unauthorized alterations to data (whether intentional or accidental) can lead to disputes, report misstatements, and (in the case of fraudulent alterations) financial losses. It is important we have a way to ensure our data is changed or modified in a way that causes harm or destruction.

Like confidentiality, integrity can likewise be compromised during data transfers through either man-in-the-middle attacks (where attackers can intercept the data, make changes, and then forward the altered data to the intended recipient) or through a direct hack on the server.

### Availability

This is super simple. It is being able to access the service or information when needed.

### Technical Solutions for Confidentiality in Enterprise file transfers

Let's now discuss some of the popular methods for securing file transfer confidentiality. Encryption is by far the one most closely associated with confidentiality, so let's start with that. Encryption basically renders data unreadable, thereby preserving that data's confidentiality. The data can become readable again only after it's decrypted.

Encryption solutions are usually grouped into two categories: those that encrypt data-at-rest and those that decrypt data-in-transit. File transfers require both. That's because, as mentioned earlier, threats to file transfer confidentiality exist both while the files are traversing the network (data in transit) and while they're stored on the server.


Authentication is also a powerful way to secure who has access to data. This is one of the most common forms of confidentiality.

### Integrity in enterprise file transfers
To achieve data integrity in your file transfers, you can use hash functions and digital signatures], security elements that are readily available in secure file transfer protocols like FTPS, HTTPS, SFTP, and WebDAVs. These solutions will enable file transfer recipients to determine if the files they receive have been tampered along the way.

### Availability in EFT


The best way to ensure (file transfer) service availability is to set up a high availability (HA) cluster. There are two ways to do this. The first one would entail setting up one or more failover server(s) that can immediately take over should the primary server go down. This is known as an active-passive high availability configuration.

Alternatively, you can set up two or more server (s) in such a way that they are both active servers. This is known as an active-active high availability configuration. The main purpose of an active-active HA configuration is to distribute the workload and reduce the chance of a server from going down due to overload.



# What is Hashing? Why is it important?

Hashes are the products of cryptographic algorithms designed to produce a string of characters. Often these strings have a fixed length, regardless of the size of the input data. Take a look at the above chart and you’ll see that both “Fox” and “The red fox jumps over the blue dog” yield the same length output.

Now compare the second example in the chart to the third, fourth, and fifth. You’ll see that, despite a very minor change in the input data, the resulting hashes are all very different from one another. Even if someone modifies a very small piece of the input data, the hash will change dramatically.

MD5, SHA-1, and SHA-256 are all different hash functions. Software creators often take a file download—like a Linux .iso file, or even a Windows .exe file—and run it through a hash function. They then offer an official list of the hashes on their websites.








### Class Questions

- 1. You have been made responsible for the company’s file server. How would you preserve the three elements of the CIA triad?

By ensuring steps and policies/procedures are in place to ensure only authorized people have access.
By providing methods to check files for tampering.
By ensuring servers are up and software is set up to monitor server status.


- 2. Explain how hashing verifies data integrity using non-technical terms.

Hashing is a way you can compare two files, to check to see if one is forged in anyway. Your pretty much playing the card game match, but with information.


- 3. How is hashing and encryption different?

Encryption is used to protect access to a file. Hashing is to check if the file has been altered in anyway. 
