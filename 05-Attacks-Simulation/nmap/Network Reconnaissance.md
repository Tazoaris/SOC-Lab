The objective here was to simulate network discovery by using nmap and how wazuh logs this.



The Windows test target - 192.168.0.108. Kali ran inside VirtualBox using a NAT interface (10.0.2.15 inside the VM).


Ran: `nmap -sT -Pn -p 135,139,445 192.168.0.108`
`-sT` - TCP connect scan
`-Pn` - skipped host discovery
`-p` - limited scanning to Windows service ports 135, 139, and 445.
The scan was limited to the endpoint. It generated network connection activity that Windows Firewall logged and Wazuh analyzed.

The Windows-side firewall logging and Wazuh decoding were configured separately, I've omitted their configuration since it was not a part of the attack simulation and its analysis.


nmap used a TCP connect scan of the endpoint's service ports:
1. Port 135 - RPC (Remote Procedure Call)
2. Port 139 - NetBIOS
3. Port 445 - SMB (Server Message Block)

I chose these ports as they are core windows networking services a threat actor could be interested in.

RPC - Threat actors may investigate RPC services to identify potentially vulnerable services. Remote management operations and communication between systems may be comrpomised.
NetBIOS - exposed NetBIOS services might be used to gather information on computers, domains, resources.
SMB - used for file and printer sharing. Might be abused for ransomware lateral movement if a connected device has been compromised. Older SMB versions have serious vulnerabilities, sucha s EternalBlue.


A TCP connect scan tries to establish TCP connections to the targeted ports. It doesn't automatically exploit a service.
The selected ports were reachable and produced firewall records.

The Wazuh Agent forwarded the windows firewall logs.
The appropriate custom alerts were triggered.

MITRE ATT&CK: T1046
Network Service Discovery -  covers behavior aimed at identifying accessible network services. 
nmap scan provided an example of this behavior. The mapping matches activity that was intentionally performed.



