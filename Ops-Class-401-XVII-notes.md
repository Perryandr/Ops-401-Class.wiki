# Virtual Private CLoud (VPC)

## What is it?
VPC is a public cloud offering that lets an enterprise establish its own private cloud computing environment. This is built on a shared public cloud infrastructure. 

## What are some features and benefits?

### Features 
- Agility: Control the size of your virtual network and deploy cloud resources whenever your business needs them. You can scale these resources dynamically and in real-time.

- Availability: Redundant resources and highly fault-tolerant availability zone architectures mean your applications and workloads are highly available.

- Security: Because the VPC is a logically isolated network, your data and applications won’t share space or mix with those of the cloud provider’s other customers. You have full control over how resources and workloads are accessed, and by whom.

- Affordability: VPC customers can take advantage of the public cloud’s cost-effectiveness, such as saving on hardware costs, labor times, and other resources.


### Benefits
- Flexible business growth: Because cloud infrastructure resources—including virtual servers, storage and networking —can be deployed dynamically, VPC customers can easily adapt to changes in business needs.

- Satisfied customers: In today’s “always-on” digital business environments, customers expect uptime ratios of nearly 100%. The high availability of VPC environments enables reliable online experiences that build customer loyalty and increase trust in your brand.

- Reduced risk across the entire data lifecycle: VPCs enjoy high levels of security at the instance or subnet level, or both. This gives you peace of mind and further increases the trust of your customers.

- More resources to channel toward business innovation: With reduced costs and fewer demands on your internal IT team, you can focus your efforts on achieving key business goals and exercising core competencies.


## Architecture and its tiers.

### Architecture
In a VPC, you can deploy cloud resources into your own isolated virtual network. These cloud resources—also known as logical instances—fall into three categories.

- Compute: Virtual server instances (VSIs, also known as virtual servers) are presented to the user as virtual CPUs (vCPUs) with a predetermined amount of computing power, memory, etc.

- Storage: VPC customers are typically allocated a certain [block storage](https://www.ibm.com/topics/block-storage) quota per account, with the ability to purchase more. It is akin to purchasing additional hard drive space. Recommendations for storage are based on the nature of your workload.

- Networking: You can deploy virtual versions of various networking functions into your virtual private cloud account to enable or restrict access to its resources. These include public gateways, which are deployed so that all or some areas of your VPC environment can be made available on the public-facing Internet; [load balancers](https://www.ibm.com/topics/load-balancing), which distribute traffic across multiple VSIs to optimize availability and performance;  and routers, which direct traffic and enable communication between network segments. Direct or dedicated links enable rapid and secure communications between your on-premises enterprise IT environment or your private cloud and your VPC resources on public cloud.




### Three-Tier Architecture
The majority of today’s applications are designed with a three-tier architecture comprised of the following interconnected tiers:

- The web or presentation tier, which takes requests from web browsers and presents information created by, or stored within, the other layers to end users.

- The application tier, which houses the business logic and is where most processing takes place.

- The database tier, comprised of database servers that store the data processed in the application tier.

To create a three-tier application architecture on a VPC, you assign each tier its own subnet, which will give it its own IP address range. Each layer is automatically assigned its own unique ACL.



### Class Questions
- 1. What are some of the key features of the VPC model?

Some key features included agility, availability, security, and affordability.


- 2. What are the three tiers that comprise the three-tier architecture model?

- Web or Presentation Tier
- Application tier
- Data base tier



- 3. Describe the difference between a VPC and a VPN to someone you know from a previous job.


VPN is a secured connection or bridge connecting one network to another. It is a way for me to talk to you while not having to worry if someone is listening in on us.
VPC is a way for you to build an entire network but in a virtual way. You don't have to buy all the hardware or supply the power to maintain it. You just pay to use it. This allows you to build your own network that is protected from the public looking in on it.