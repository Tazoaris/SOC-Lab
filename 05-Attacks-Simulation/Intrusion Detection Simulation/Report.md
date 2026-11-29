My aim here was to simulate a 5 stage attack on the windows endpoint using -
network service discovery, local account enumeration, powershell process execution, scheduled-task registratio, rapid modification of files.


Wazuh received security evidence from Windows telemetry sources. Pre-existing and custom rules produced alerts at each stage. The exercise concluded with a chronological reconstruction of the alerts, a mapping to MITRE ATT&CK, a hypothetical response plan for a real unauthorized event.



Data sources - Windows Firewall, Sysmon, Task Scheduler, 
Highest observed Wazuh severity - Level 10 for rapid file modifications.
First recorded simulation reference - 07:03:45
Latest visible simulation alert - 07:17:12



Stage 1 — Kali Linux network reconnaissance
Ran: `nmap -sT -Pn -p 135,139,445 192.168.0.108`
This performed a TCP connect scan against the Windows endpoint's RPC/NetBIOS/SMB ports. It created the Windows Firewall records used by Wazuh rules 676770 and 676771.

From this point on, it should be assumed that the attacker gained access to the system through a vulnerability.



Stage 2 — Windows Powershell account discovery
Ran: `powershell.exe -NoProfile -Command "Get-LocalUser"`
This launched a new powershell process to enumerate local Windows accounts.


Stage 3 — Windows Powershell process/script execution:
Ran: `powershell.exe -NoProfile -ExecutionPolicy Bypass -File "C:\SOC-Lab\Intrusion-Simulation\stage3.ps1"`
The harmless script aims designed to append a timestamped execution marker to a lab log. The reported Wazuh rule `92027` confirms a nested PowerShell process


Stage 4 — Windows Powershell scheduled-task registration:
Ran: `$action = New-ScheduledTaskAction -Execute "powershell.exe" -Argument '-NoProfile -ExecutionPolicy Bypass -File "C:\SOC-Lab\Intrusion-Simulation\stage3.ps1"'
$trigger = New-ScheduledTaskTrigger -AtLogOn -User $env:USERNAME
Register-ScheduledTask -TaskName "SOC-Lab-Intrusion-Persistence" -Action $action -Trigger $trigger -Description "Authorized SOC Lab intrusion simulation"`

This registered a temporary logon-triggered task that would start the lab script under the configured user context. Task creation was detected by Wazuh rule 60228.


Stage 5 — Windows Powershell test file modifications
Ran: `$lab = "C:\SOC-Lab\FIM-Test\Ransomware-Simulation"
Get-ChildItem $lab -Filter "*.txt" -File | ForEach-Object {
    Add-Content -Path $_.FullName -Value "MULTI-STAGE INTRUSION SIMULATION $(Get-Date -Format o)"
}`


This appended a timestamped marker to 20 disposable text documents, generating FIM alerts 676772 and high-severity burst correlation 676773. It did not encrypt or destroy the files.


MITRE ATT&CK Assessment:
T1046 — Network Service Discovery: Supported by the Nmap test and corresponding firewall alerts. Discovery was simulated; remote compromise was not established.
T1087.001 — Account Discovery: Local Account: Supported by Sysmon process creation and custom rule 676768.
T1059.001 — PowerShell: Supported by Sysmon and rule 92027; the visible alert alone does not establish the script's complete behavior.
T1053.005 — Scheduled Task: Supported by task-registration alerts.
T1486 — Data Encrypted for Impact. Rapid modification was simulated without encryption.


Incident Classification:
Disposition: Authorized security simulation / benign true positive.
Highest observed Wazuh alert level: 10.


Detection and Triage:
Confirm the affected endpoint, event chronology, and original event times versus Wazuh alert times.
Check whether vulnerability scans, PowerShell administration, scheduled tasks, and bulk file changes were authorized.
Investigate process GUIDs, command lines, parent processes, users, task actions, and related authentication activity.
Verify the network source.
Determine how many unique files changed and whether there is evidence of encryption, ransom notes, backup interference, or data loss.
Preserve relevant Wazuh alerts, original Windows logs, file hashes, and a documented case timeline.


