# Cloud Security and Breach Lessons Learned

## What attack are we investigating?
The attack was against an AWS instance operated by a major US-Based financial institute. 

The attack exposed over 106 million people from the United States and Canada, with 100 million being US based.  

Several weaknesses in the AWS set up include:
- Misconfiguration of the firewall at the application layer
- Permissions set by the Financial institute were broader than intended.
- Gained access to S3 buckets by calling AWS S3 list and Sync
- SSRF(Server side request forgery) attack using AWS metadata service










### Class Questions

    
- 1. What were the three commands used for the attack?
    
CLI commands used in the attack were
- http://169.254.169.254/iam/security-credentials 
- $ aws s3 ls
- $ aws s3 sync s3://somebucket


- 2. What misconfiguration of AWS components allowed the attacker to access sensitive data?
    
Misconfiguration of the firewall at the application level and too many privileges given to a certain account.

- 3.What are two of the AWS Governance practices that could have prevented such attack?

- 1: AWS IAM Enforce least privileged IAM controls
- 2:AWS S3L- Ensure S3 buckets do not allow FULL_CONTROL access to AWS authenticated users via S3 ACLs. 
