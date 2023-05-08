# Amazon Guard Duty

## What is it?

Amazon Guard Duty is a security monitoring service that analyzes and processing foundational data sources. Some examples are"
- AWS Cloudtrial
- AWS CloudTrail management events
- VPC flow logs 
- DNS logs
- Kubernetes audit logs
- RDS log activity
- S3 logs
- EBS volumes
- Lambda network activty logs

It uses threat intelligence feeds, such as lists of malicious IP addresses and domains, mixed with machine learning to identify unexpected, potentially unauthorized, and malicious activity within the AWS environment. GuardDuty informs you of the status of your AWS environment by producing security findings that you can view in the GuardDuty console or through Amazon EventBridge. GuardDuty also provides support for you to export your findings to an Amazon Simple Storage Service (S3) bucket, and integrate with other services such as AWS Security Hub and Detective.



### Using GuardDuty
GuardDuty Console: The console is a browser-based interface to access and use GuardDuty. The GuardDuty console provides access to your GuardDuty account, data, and resources.

AWS command line Tools: With AWS command line tools, you can issue commands at your system's command line to perform GuardDuty tasks and AWS tasks. The command line tools are useful if you want to build scripts that perform tasks.

GuardDuty HTTPS API: You can access GuardDuty and AWS programmatically by using the GuardDuty HTTPS API, which lets you issue HTTPS requests directly to the service.


AWS SDKs: AWS provides software development kits (SDKs) that consist of libraries and sample code for various programming languages and platforms (Java, Python, Ruby, .NET, iOS, Android, and more). The SDKs provide a convenient way to create programmatic access to GuardDuty. 





### Class Questions

- 1. What are some of the IoCs that GuardDuty can detect?

Some Indicators of Compromise (IoCs) that can be detected are
- Malware
- Trojans
- DNS requests
- Port Scans
- escalation of privileges
- use of exposed credentials
- discovery of usual patters
- Data moving and extracting


- 2. What are some of the data sources which GuardDuty can use?

GuardDuty can use the following Data sources:
- CloudTrail logs
- AWS CloudTrail management events
- VPC flow logs
- DNS logs
- AWS configuration logs
- AWS security hub


- 3. How does GuardDuty use access behavior to spot potential malicious activity?

It combines a mix of technologies, intelligence feeds, and lists of malicious ips and domains to create a data base to watch for MO's or behaviors that are out of the normal and malicious in nature. 




