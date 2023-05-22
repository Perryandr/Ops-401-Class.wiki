# PowerShell Empire

## What is it?
Empire was released in 2015 at the BSides Las Vegas security conference to show how PowerShell could be used beyond the infection stage of an attack. Its open-source nature and modular architecture allowed it to grow and fulfill the needs of offensive security teams, who saw in it an opportunity to test defenses by imitating attacks from real threat actors.
One of its major advantages is that it uses encrypted communication with the command and control server and made it difficult to detect its traffic, especially in large networks.



### Why is it no longer maintained?
The Empire post-exploitation framework used by hackers of all hats has been discontinued this week, passing the torch to newer tools for offensive activities.

He said that the project fulfilled its original purpose, that of showing PowerShell's post-exploitation capabilities and raising awareness to advanced actors using PowerShell for malicious operations.

The researcher further explains that the decision was supported by "the security optics and improvements that have been provided by Microsoft in the past few years."
Basically it was to be replaced with better attacking tools.











### Class Questions

- 1. What is one of the major advantages of PowerShell Empire?
    
It is a widely available scripting language used on the Windows System. This allows for more attacks to be carried out successfully. 

- 2. What are some of the APT groups that have been known to use PS Empire and into which step of the Cyber Kill Chain does the use of PS Empire fall?
    
Some groups that have used it are Cozy Bear, OceanLotus, and OilRig. Usually, PowerShell empire falls under exploitation part of the cyber kill chain.



- 3. What are the four main components needed to pull off an attack using PS Empire?
   
-  Listener: A listener is set up on the attacker's machine, which waits for incoming connections from compromised systems.
- Stagers: Stagers are small scripts or executables that are used to establish a connection between the compromised system and the attacker's listener.
- Modules: Modules are scripts or commands that are executed on the compromised system to perform specific actions, such as reconnaissance, privilege escalation, or lateral movement.
- Agents: Agents are the payloads delivered to compromised systems, providing the attacker with control and access to the target environment.




