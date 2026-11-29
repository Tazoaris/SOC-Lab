After connecting the Windows 10 laptop to the Wazuh SIEM as agent 001 (windows-lab-endpoint),
it was already receiving System events. I added Microsoft Sysmon for richer telemetry.
The goal was to verify that Sysmon events reached Wazuh, inspect an alert based on Sysmon telemetry, and write a custom rule that could be triggered deliberately.


The Windows laptop communicates with the Wazuh Manager through previously configured VirtualBox NAT port forwarding. 
Wazuh Dashboard access remains on the Host-only management network.

Sysmon is a Windows system-monitoring utility from Microsoft Sysinternals. 
It writes detailed activity records to the Windows Event Log. 
Wazuh then collects those logs through its windows agent, evaluates them against detection rules, and displays generated alerts in the Dashboard.
A Sysmon Event ID identifies the recorded activity type. For example, Event ID 1 means process creation.
A Wazuh rule ID identifies the Wazuh detection that matched the event. The IDs are not interchangeable.

Example:
1. Windows activity occurs
2. Sysmon records the activity in Microsoft-Windows-Sysmon/Operational
3. Wazuh Agent reads the configured Windows Event Log channel.
4. Wazuh Manager decodes the event and checks detection rules.
5. Matching alerts are forwarded by Filebeat to Wazuh Indexer.


Installed Sysmon for the Windows 10 laptop via powershell commands:

1. New-Item -ItemType Directory -Path "C:\SOC-Lab\Sysmon" -Force

Invoke-WebRequest `
  -Uri "https://download.sysinternals.com/files/Sysmon.zip" `
  -OutFile "C:\SOC-Lab\Sysmon\Sysmon.zip"

Expand-Archive `
  -Path "C:\SOC-Lab\Sysmon\Sysmon.zip" `
  -DestinationPath "C:\SOC-Lab\Sysmon" `
  -Force
2. Get-AuthenticodeSignature "C:\SOC-Lab\Sysmon\Sysmon64.exe" |
  Select-Object Status, SignerCertificate
3. & "C:\SOC-Lab\Sysmon\Sysmon64.exe" -accepteula -i



Sysmon was storing logs locally, but Wazuh needed to be able to read the sysmon logs.

Commands:
1. $conf = "C:\Program Files (x86)\ossec-agent\ossec.conf"
Copy-Item $conf "$conf.bak"
For backup
2. notepad.exe $conf
to open the config file.
3. <localfile>
   <location>Microsoft-Windows-Sysmon/Operational</location>
   <log_format>eventchannel</log_format>
 </localfile>
added this XML text to make sure that Wazuh read Sysmon logs.
4. [xml]$config = Get-Content $conf -Raw
"XML syntax valid"

Validated XML syntax just in case.






First Sysmon-Wazuh detection:


Firstly, I set the filters to: 'agent.id: 001' and 'data.win.system.providerName: Microsoft-Windows-Sysmon'
Alerts from windows-lab-endpoint appeared, confirming the Sysmon event channel was being collected and some events were matching Wazuh detection rules.

details from one of the alerts:
Wazuh rule ID: `92031` 
Rule description:  `Discovery activity executed` 
Sysmon event ID:  `1` — Process Creation 
Executable image:  `C:\Windows\SysWOW64\net1.exe` 
Command line:  `C:\Windows\system32\net1 user` 
Account:  `NT AUTHORITY\SYSTEM` 
Working directory:  `C:\Program Files (x86)\ossec-agent\` 

I used this alert to verify Sysmon -> Wazuh pipeline, not as a potential attack.
However, it is also used as a discovery technique by threat actors.

Furthermore, I checked the exact logging configs on the Wazuh server(Guest OS):
Run: sudo grep -E '<logall>|<logall_json>|<log_alert_level>' /var/ossec/etc/ossec.conf
Result: <logall>no</logall>
<logall_json>no</logall_json>
<log_alert_level>3</log_alert_level>

This means that not everything is being logged. I'll keep the configurations as is, to avoid more overhead on the logs.




Creating a first custom detection rule:

1. 'sudo cp /var/ossec/etc/rules/local_rules.xml /var/ossec/etc/rules/local_rules.xml.bak'
Back up the current rules.
2. 'sudo nano /var/ossec/etc/rules/local_rules.xml'
use nano to edit the local_rules.xml
3. Add rule. XML log_format
'<group name="soc_lab,windows,sysmon,">
  <rule id="676767" level="5">
    <if_group>sysmon_event1</if_group>

    <field name="win.eventdata.image" type="pcre2">(?i)\\notepad\.exe$</field>
    <field name="win.eventdata.commandLine" type="pcre2">(?i)wazuh-rule-test\.txt</field>

    <description>SOC Lab: Test file opened via Notepad</description>
    <group>soc_lab_test,process_creation,</group>
  </rule>
</group>'

id="676767":                                Identifier used in this first successful test
level="5":                                  Sets the alert's Wazuh severity level
<if_group>sysmon_event1</if_group>:         Selects Sysmon process creation events
win.eventdata.image:                        Requires the process path to end with \notepad.exe, case-insensitively
win.eventdata.commandLine:                  Requires the command line to contain wazuh-rule-test.txt
description:                                Text shown when the alert is triggered

On the windows laptop, I tried triggering this rule via the powershell.

Command: New-Item -ItemType Directory -Path "C:\SOC-Lab" -Force

Set-Content -Path "C:\SOC-Lab\wazuh-rule-test.txt" `
-Value "SOC Lab custom detection rule test."

Start-Process notepad.exe -ArgumentList "C:\SOC-Lab\wazuh-rule-test.txt"

Result: The rule was triggered, logged, and seen in the Wazuh Dashboard.




Overreview:

1. Downloaded and configured Sysmon for Windows 10 laptop.
2. Configured Wazuh to read Sysmon logs
3. Analyzed the first and the cusom system alerts through Wazuh.
4. Added another custom detection rule, that maps to MITRE ATT&CK framework as well.





