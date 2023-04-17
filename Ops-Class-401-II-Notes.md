# AWS Architecture

## AWS Abstractions
Separation of duties from customer and provider. There are things AWS will do and there are things the customer will do.


### The different abstraction levels

The reason why the line above is oblique is because it needs to intercept different compute abstraction levels. If you think about what happened in the last 20 years of IT, we have seen a surge of different compute abstractions that changed the way people consume CPU and Memory resources. It all started with physical (x86) servers back in the 80s, and then we have seen the industry adding abstraction layers over the years (for example, hypervisors, containers, functions).

The higher you go in the abstraction levels, the more the cloud provider can add value and can offload the consumer from non-strategic activities. A lot of these activities tend to be “undifferentiated heavy lifting.” We define this as something that AWS customers have to do but that don’t necessarily differentiate them from their competitors (because those activities are table-stakes in that particular industry).


### The container abstraction

With the rise of microservices, a new abstraction took the industry by storm in the last few years: containers. Containers are not a new technology, but the rise of Docker a few years ago democratized access. You can think of a container as a self-contained environment with soft boundaries that includes both your own application as well as the software dependencies to run it. Whereas an instance (or VM) virtualizes a piece of hardware so that you can run dedicated operating systems, a container technology virtualizes an operating system so that you can run separated applications with different (and often incompatible) software dependencies.

And now the tricky part. Modern containers-based solutions are usually implemented in two main logical pieces:

    A containers control plane that is responsible for exposing the API and interfaces to define, deploy, and lifecycle containers. This is also sometimes referred to as the container orchestration layer.
    A containers data plane that is responsible for providing capacity (as in CPU/Memory/Network/Storage) so that those containers can actually run and connect to a network. From a practical perspective this is typically a Linux host or less often a Windows host where the containers get started and wired to the network.

And now the tricky part. Modern containers-based solutions are usually implemented in two main logical pieces:

- A containers control plane that is responsible for exposing the API and interfaces to define, deploy, and lifecycle containers. This is also sometimes referred to as the container orchestration layer.
- A containers data plane that is responsible for providing capacity (as in CPU/Memory/Network/Storage) so that those containers can actually run and connect to a network. From a practical perspective this is typically a Linux host or less often a Windows host where the containers get started and wired to the network.



### The function abstraction

At re:Invent 2014, AWS introduced another abstraction layer: [AWS Lambda](https://aws.amazon.com/lambda/). Lambda is an execution environment that allows an AWS customer to run a single function. So instead of having to manage and run a full-blown OS instance to run your code, or having to track all software dependencies in a user-built container to run your code, Lambda allows you to upload your code and let AWS figure out how to run it at scale.

The key point about Lambda is that you don’t have to manage the infrastructure underneath the function you are running. No need to track the status of the physical hosts, no need to track the capacity of the fleet, no need to patch the OS where the function will be running. In a nutshell, no need to spend time and money on the undifferentiated heavy lifting.


### The bare metal abstraction

Also known as the “no abstraction.” This gives users access to the hardware they will be using. 


### The full container abstraction (for lack of a better term)

Now that we covered all the abstractions, it is time to go back and see if there are other optimizations we can provide for AWS customers. When we discussed the container abstraction, we called out that while there are two different fully managed containers control planes (ECS and EKS), there wasn’t a managed option for the data plane.

Some customers were (and still are) happy about being in full control of said instances. Others have been very vocal that they wanted to get out of the (undifferentiated heavy-lifting) business of managing the lifecycle of that piece of infrastructure.








### Class Questions 


- Explain the levels of abstraction in AWS to someone without a technical background.
At the lowest levels, users have more control of the components to make the choices they want for their needs. The middle levels is a common ground between AWS and the user. Users can manage more, but don't have to worry about things like physical components. At the highest level, AWS provides pre-built applications and services which are designed to be easy to use and do not require any technical skills to function.

- What are the control plane and data plane responsible for in container abstraction?
The control plane is responsible for keeping everything on track. This can be when updates are installed, schedules are made, or even when and how one will scale it. 
The data plane handles the actual moving of data between end points and networks. Together, they manage and run the actual network.


- Where does AWS Lambda fall in the layers of abstraction and what makes it so special?
Lambda operates on the function layer as an execution environment. Lambda allows user to run a single function. Lambda allows you to upload your code and let AWS figure out how to run it at scale. A key point is Lambda will manage the infrastructure for you. 
