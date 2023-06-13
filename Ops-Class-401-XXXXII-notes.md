

1. Name the six credential-gathering techniques which Mimikatz is able to perform and explain how two of them work.

The six credential-gather techniques are:
- Pass-the-hash
- pass-the-ticket
- overpass-the-hash
- Kerberoast golden tickets
- Kerberoast silver tickets
- pass-the-cache.

Explain two: 
Pass-the-hash technique uses the NTLM hash, which Windows used to store password data. Mimikatz passes this hash string to the target computer to log in without needing to crack the actual password. Another technique, the Kerberoast golden tickets, exploits a hidden account called KRBTGT that encrypts all other tickets. A golden ticket provides non-expiring domain admin credentials to any network computer.




2. What are four ways we can defend against Mimikatz attacks. Explain how two of the mitigations can stop Mimikatz.

Four ways to defend against Mimikatz attacks include:
- restricting admin privileges
- turning off debug privileges
- disabling password caching
- configuring additional Local Security Authority (LSA) protections

Explain Two:
Restricting admin privileges limits the access points for an attacker, as only a limited number of users would have the privileges that Mimikatz needs to function. Disabling password caching can help as well, since Windows caches password hashes in their system registry, which Mimikatz can access. By setting Windows to cache zero recent passwords, you reduce the chances of Mimikatz finding a usable password hash.

