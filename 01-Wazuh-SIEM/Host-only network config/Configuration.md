Host-only networking allows between the host and the VMs. Virtual network will not be exposed to my LAN.

To configure the Host-only network in VirtualBox:
1. Navigated to the Network section in VirtualBox Manager
2. Created a new Host-Only network with the name vboxnet0
3. Manually configured the adapter. Private IPv4 Address: 192.168.56.1/24
4. Manually configured the DHCP Server(IP - 192.168.56.2/24) IP address pool - 192.168.56.100-254. 255 will be used as a broadcast address.
5. Navigated into SOC-Ubuntu-Server vm's network settings. Enabled Adapter 2 and attatched to the previously configured vboxnet0 host-only network option.

After these steps, I booted up the virtual machine again.
Ran: 'ip -br addr'
Result: Verified that the host-only network has been successfully configured, VirtualBox DHCP has assigned the address 192.168.56.100, the first usable address of the previously
configured DHCP pool, to this machine.
Ran: 'sudo systemctl is-active wazuh-manager wazuh-indexer wazuh-dashboard filebeat'
Result: Confirmed that the wazuh SIEM services are active after the reboot.
