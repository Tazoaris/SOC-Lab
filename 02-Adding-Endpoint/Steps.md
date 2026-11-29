After successfully deploying Wazuh SIEM on an Ubuntu Server virtual machine and configuring the Host-only network, the next objective was to connect an external endpoint to the SIEM.
My PC runs Linux and hosts the Wazuh Server inside VirtualBox.
Due to hardware limitations (primary computer's 8 GB of RAM) running several virtual machines simultaneously could not be done.
Therefore, I decided to use a separate Windows 10 laptop as the monitored endpoint.
The laptop also has VirtualBox and a Kali Linux virtual disk, which will later be used for attack simulations.
Both physical computers belong to the same home network.

Current Devices:

Primary PC        OS: Ubuntu Linux     Role: VirtualBox host and management workstation
Ubuntu Server VM  OS: Ubuntu Server    Role: Wazuh SIEM
Laptop            OS: Windows 10       Role: 10 Monitored endpoint
Kali Linux VM:    OS: Kali Linux       Role: Future attack simulation machine




Network Configuration:

Primary PC:                      192.168.0.106        Physical host LAN address
Laptop:                          192.168.0.108        Monitored endpoint LAN address
Wazuh VM — NAT:                  10.0.2.15            Internet connectivity
Wazuh VM — Host-only:            192.168.56.100       SIEM management
VirtualBox Host-only adapter:    192.168.56.1         Host-side management interface


The Wazuh virtual machine has two network interfaces:

enp0s3: Connected to VirtualBox NAT.
enp0s8: Connected to the VirtualBox Host-only network.

Both interfaces belong to the Ubuntu Server virtual machine.
The Wazuh Dashboard is a service running inside Ubuntu Server, not a separate network interface.



Commands:

On the primary Ubuntu PC:

'ip -br addr'

This command displayed the network interfaces and their assigned IP addresses.
The physical Ethernet interface had the address 192.168.0.106/24.


I attempted to ping the Windows laptop:

Run: 'ping 192.168.0.108'

The ping failed. However, the reverse test from the Windows laptop succeeded:

Run: 'ping 192.168.0.106'

This confirms Windows laptop could reach the Ubuntu host using ICMP.
The failed ping in the opposite direction was caused by Windows Firewall ICMP restrictions.


Additional Network Configuration:

The Wazuh Server was accessible from the primary Ubuntu PC through: https://192.168.56.100
However, the Windows laptop could not directly access this address.
This is because the VirtualBox Host-only network is local to the primary computer and its connected virtual machines.

Similarly, the Wazuh VM's NAT address - 10.0.2.15 is not directly accessible to other devices on the home network.
To solve this, I decided to use VirtualBox NAT port forwarding, which would allow the Windows laptop to communicate with the Wazuh Manager through the primary Ubuntu computer.


Furthermore, my ISP restriscts internet-facing router port forwarding.
To circumvent this, I decided to utilize VirtualBox NAT port forwarding within the same LAN.




Before configuring VirtualBox, I checked whether the Wazuh Manager was listening for incoming agent connections.

Ran: ' sudo ss -tlnp | grep -E ':(1514|1515)\b' '


ss: Displays socket information.

-t: Shows TCP sockets.
-l: Shows listening sockets.
-n: Displays numeric addresses and ports.
-p: Displays the associated processes.
grep -E: Filters output based on the input.
(1514|1515): The input for grep -E matches either port number.
\b: Matches a word boundary.

Result:

Port: TCP 1514      Process: wazuh-remoted      Purpose: Agent communication
Port: TCP 1515      Process: wazuh-authd        Purpose: Agent enrollment

Both services were are listening on 0.0.0.0, which means they can accept connections on all IPv4 interfaces inside the VM.
This confirms that the Wazuh Manager is prepared to accept agent connections.




Before exposing the Wazuh agent communication ports to the home network, I inspected the primary PC's firewall configuration.

Run: 'sudo ufw status verbose'
Result: Status: inactive


Next, I checked firewall rules.

Ran: 'sudo ufw show added' and 'sudo nft list ruleset'
Result: No preconfigured rules.


Next, I checked listening UDP sockets.

Ran: 'sudo ss -ulnp'
Result: Revealed UDP sockets associated with VirtualBox, Avahi, time synchronization, etc...



Security Considerations:

Enabling a firewall with a default-deny incoming policy could affect applications that depend on unsolicited incoming connections.
Since I do not rely on the services listed after ss checks, I proceeded to implement a restrictive incoming firewall policy,
while making sure normal outbound connections would remain permitted.

I configured the firewall rules via UFW - stateful packet filtering.

Ran: 'sudo ufw default deny incoming' and 'sudo ufw default allow outgoing' on the primary PC.
Result: These commands make sure to deny incoming connection requests and allow outgoing traffic.

Ran: 'sudo ufw allow in on enp0s3 proto tcp from 192.168.0.108 to 192.168.0.106 port 1514'
Ran: 'sudo ufw allow in on enp0s3 proto tcp from 192.168.0.108 to 192.168.0.106 port 1515'
Result: I only allowed incoming TCP connections on enp0s3 interface, from the aforementioned windows laptop, to my host PC on ports 1514 and 1515.
        Packets from the laptop -> Host OS -> forwards to Guest OS and communication is established on Wazuh communication ports.
Ran: 'sudo ufw enable'
Result: The firewall rules have gone into effect.

These steps were used to enforce least-privilege network access.

Post-configuration:

1. Host OS can still access the internet.
2. Wazuh VM can still access  the internet. 
3. Wazuh Dashboard remains accessible from the Host OS through Host-only network.
4. No desktop processes have been disturbed.



Next, I configured NAT port forwarding for the Wazuh Server VM:

The laptop connects to PC at 192.168.0.106.
VirtualBox receives connections on 1514 and 1515 ports, which gets forwarded to Wazuh Server at 10.0.2.15.
Therefore, a connection path has been established between the Windows agent and the Wazuh Manager.
The Wazuh Dashboard remains accessible only through the separate Host-only management network.
No port forwarding has been configured on my home router.



Commands:

Run: 'sudo systemctl is-active wazuh-manager wazuh-indexer wazuh-dashboard filebeat'
Result: active

Run: 'ip -br addr'
Result: The VM retained its ip addresses.
        enp0s3: 10.0.2.15/24
        enp0s8: 192.168.56.100/24

Run(Host OS): 'sudo ss -tlnp | grep -E ':(1514|1515)\b'
Result: showed that VirtualBoxVM process is listening on these ports.

Run(Windows Laptop): 'Test-NetConnection 192.168.0.106 -Port 1514' and same for port 1515
Result: True.
The tests confirmed that connection can be establised on Wazuh communication ports from the Windows laptop to the Host OS, which directs traffic to the VM.




Enrolling windows laptop as an agent:


Commands:

Run: Invoke-WebRequest `
  -Uri "https://packages.wazuh.com/4.x/windows/wazuh-agent-4.14.10-1.msi" `
  -OutFile "wazuh-agent-4.14.10-1.msi"
Result: package was downloaded.

Issue: While attempting installation I encountered an error code 1603.
Fix: Start powershell with administrator privileges.

Run: msiexec.exe /i ".\wazuh-agent-4.14.10-1.msi" /qn `
  WAZUH_MANAGER="192.168.0.106" `
  WAZUH_REGISTRATION_SERVER="192.168.0.106" `
  WAZUH_AGENT_NAME="windows-lab-endpoint"
Result: successful.

The Manager and registration server addresses were both set to 192.168.0.106 because the agent communicates through the Host OS's VirtualBox NAT forwarding rules.

Run: 'Start-Service wazuhsvc' and 'Get-Service wazuhsvc'
Result: Confirmed that Wazuh Agent is now successfully installed, up and running on the laptop.
        Confirmed in the Wazuh Dashboard as well.


        

        
Overreview:


1. The Wazuh Dashboard remains accessible through the Host-only network rather than being forwarded to the home LAN.
2. Only TCP ports 1514 and 1515 were selected for agent-related port forwarding.
3. The UFW configurations make sure that only the laptop has Wazuh agent access in my home LAN.
4. Port forwarding was not configured on my router, therefore the communication path remains only within the LAN.
5. Windows has been enrolled as an agent.










