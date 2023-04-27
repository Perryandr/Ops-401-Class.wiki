# Public Key Infrastructure (PKI)

## What is it? 
PKI is the backbone of authentication on the world wide web. It is technology specifically built for all devices in the digital world. The key principle behind this technology is to have one or more trusted parties digitally sign documents certifying that a particular cryptographic key belongs to a particular user or device. This key can be used to identify the user and device. 

### More on Keys
The users and devices that have keys are often just called entities. In general, anything can be associated with a key that it can use as its identity. Besides a user or device, it could be a program, process, manufacturer, component, or something else. The purpose of a PKI is to securely associate a key with an entity. 
The trusted party signing the document associating the key with the device is called a certificate authority (CA). The certificate authority also has a cryptographic key that it uses for signing these documents. These documents are called certificates.

## How does this all work?

In the real world, there are many certificate authorities, and most computers and web browsers trust a hundred or so certificate authorities by default. A public key infrastructure relies on digital signature technology, which uses public key cryptography. The basic idea is that the secret key of each entity is only known by that entity and is used for signing. This key is called the private key. There is another key derived from it, called the public key, which is used for verifying signatures but cannot be used to sign. This public key is made available to anyone, and is typically included in the certificate document.


### Common Uses of Certificates
The most familiar use of PKI is in SSL certificates. SSL (Secure Sockets Layer) is the security protocol used on the web when you fetch a page whose address begins with https:. TLS (Transport Layer Security) is a newer version of the protocol. In practice, most websites now use the new version.

Certificates are also used for secure email in corporations. The S/MIME standard specifies a message format for signed and encrypted messaging, using the X.509 certificate formats.

### Security Limitations
While PKI is great at authentication, it has a major flaw. Any certificate authority can sign a certificate for any person or computer. This authorities exist in many countries, each having different customs and ideologies. Not to mention varying degrees of corruption that comes in all bodies of authority. 


### SSH and its Help in PKI Development

SH Communications Security was one of the early pioneers in PKI. We participated in the standardization work for X.509v3 and proposed an alternative approach called Simple Public Key Infrastructure (SPKI) to address some of the trust issues with the X.509 standard. We wrote some of the standards documents on certificate enrollment protocols. We were also selling an advanced certificate authority product called SSH Certifier from 2001 onwards. Among other things, it pioneered support for multiple certificate authorities and multiple registration authorities in the same system and using customizable policy rules for choosing the certificate authority to obtain a certificate from. 


### Class Questions

- 1. Name the three main components which make up PKI.
    
Authorizing Certificates, authorizing registrations, and storing certificates.

- 2. How would you explain, to a non-technical friend, the role PKI plays in protecting traffic between your browser and a web server.
    
PKI acts like a checkpoint guard, checking everyone's ID, making sure it is matching up to their claims and features. If someone didn't match up, it would prevent the connection and data from traveling. 


- 3. What is the main weakness of the PKI architecture?

The fact any certificate authority can sign certificates. Some silver words and a few $$ can easily get some criminals with legal certificates.





