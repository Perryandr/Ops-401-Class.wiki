# Log Clearing
The process of a hacker covering his tracks and actions to increase the chance he does not get detected or detained.


## Clearing logs

Since logs preserve the evidence trail of hacking activities, clearing logs is the logical next step for ethical hackers to know about. 
How to clear logs in Windows

There are a few ways to clear logs in Windows systems. Presented below are the top methods for performing this track-clearing tactic.

### Clearlogs.exe

One way is to use the clearlogs.exe file. Once access to the target Windows system is obtained, the file needs to be installed and then run to clear the security logs. To run the file, enter the following into a command line prompt:

clearlogs.exe -sec

This will clear security logs on the target system. To verify if it has worked, open Event Viewer and check the security logs. Voila! 

Please note — if the hacker does not remove clearlogs.exe, it will serve as hard evidence of log tampering. If this occurs in a Windows 10 system or Windows Server 2016, event ID 1102(S) will be displayed as an event, and overlooking this is a common error many beginner hackers make. 

### Meterpreter

Originally created by Metasploit and Matt “Skape” Miller in 2004, this advanced payload is a type of shell that, without getting too technical, will help to clear all logs in a Windows system in newer versions of Meterpreter. After compromising the system with Metasploit, use a Meterpreter command prompt and enter the following command:

Meterpreter > clearev

This will present the ethical hacker with a window stating that all of the security, application and system logs have been cleared.








### Class Questions
- 1. Explain some specifics of why a hacker might want to clear log files to a family member. Do not use the example from the article.

This is the act of hiding all evidence of you ever being there. Think of a person robbing a bank at night. He wants to destroy cameras and prevent the police from using footage to find him and punish him.

- 2. What are three methods by which you can clear logs in a Windows system?

- Clearlogs.exe: A file used to clear longs once access is obtained. clearlogs.exe-sec
- Meterpreter: An advanced payload that is a type of shell that will clear all logs in a windows system. Command is Meterpreter>clearev
- Clearing logs in windows Event Viewer: Go to the viewer itself and manually delete logs.



- 3. What are the four steps in the process of covering your tracks.

- Disable Auditing
- Clearing logs
- Modifying logs
- Erasing Command History


