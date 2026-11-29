This is a practical SOC home lab that was built to gain experience with - a SIEM, Incident Investigation, Linux Administration and Infrastructure Observability.
The project uses Wazuh to collect and analyze endpoint logs and Prometheus/Grafana to monitor the resources of two Linux systems.

## Lab Architecture

[![SOC Home Lab Architecture](Assets/Hero.png)](Assets/Hero.png)

Tools and Concepts:
Wazuh SIEM, Windows Sysmon, Windows Event Logs, Linux administration, VirtualBox, UFW, Nmap, File Integrity Monitoring. custom detection rules and decoders, MITRE ATT&CK, incident triage, Prometheus, 
Node Exporter, Grafana, PromQL

Each module contains the relevant configuration notes, commands, test observations, or investigation reports.

- 01-Wazuh-SIEM - Installing Wazuh on Ubuntu Server, configuring VirtualBox networking, verifying services, and troubleshooting Dashboard access.
- 02-Adding-Endpoint - Integrating a separate Windows 10 endpoint through local-network connectivity, VirtualBox NAT forwarding, and firewall configuration.
- 03-Wazuh-Sysmon-Pipeline - Installing Sysmon and forwarding Windows process-creation telemetry to Wazuh.
- 04-First-Custom-Detection - Creating and testing Wazuh rules, including repeated failed-authentication detection and basic incident analysis.
- 05-Attacks-Simulation - Nmap reconnaissance detection, FIM, ransomware-like bulk file modifications, and a five-stage intrusion simulation with a reconstructed timeline.
- 06-Grafana-Prometheus - Collecting Linux host and VM metrics with Node Exporter and Prometheus; visualizing CPU, memory, disk, network, and scrape availability in Grafana.


Key work completed
- SIEM deployment: Installed an all-in-one Wazuh environment and configured an isolated host-only management network.
- Endpoint onboarding: Connected a physical Windows 10 laptop as a Wazuh agent using restricted LAN access and NAT port forwarding.
- Endpoint telemetry: Integrated Sysmon Event ID 1 and Windows Security, Firewall, and Task Scheduler logs into Wazuh.
- Detection engineering: Tested custom Wazuh rules for account discovery, failed logons, TCP activity to selected Windows ports, and rapid file modifications.
- File Integrity Monitoring: Observed file creation (554), modification (550), and deletion (553) events in a disposable monitored directory.
- Network detection: Used Nmap to scan TCP 135, 139, and 445. Investigated individual firewall events and correlated alerts under custom rules.
- Ransomware-like behavior: Modified test documents rapidly and detected the activity using custom rules. No files were encrypted.
- Incident reconstruction: Reconstructed an authorized five-stage sequence from Wazuh timestamps and event fields, mapping observed behaviors to MITRE ATT&CK where justified.
- Infrastructure monitoring: Set up Prometheus and Grafana on Ubuntu, with Node Exporter metrics collected from the physical host and Wazuh VM.



Finally
This home lab demonstrates a working security event pipeline, custom rule implementation, windows and linux telemetry, incident reconstruction and system metrics visualization.
