Next up, I wanted to try analyzing windows authentication events.
I focused on generating on failed authentication events, detecting failed logins through wazuh,
setting a custom detection rule, mapping the activity to MITRE ATT&CK, investigate the alert and perform basic incident response and risk assessment.



Before starting the authenticaion failure analysis, I checked if Windows was recording login attempts.

Ran: 'auditpol /get /subcategory:"Logon"'
/get retrieves the in-use audit policy.
/subcategory:"Logon" displays the config for logon auditing.


Ran: 'runas /user:$env:COMPUTERNAME\SOC-TestUser cmd.exe'
This generates a login attempt, from then I typed in an incorrect password for the failed authentication to get logged.
'runas' tries to execute a program using another user's credentials.

Ran: 'Get-WinEvent -FilterHashtable @{
    LogName = "Security"
    Id = 4625
    StartTime = (Get-Date).AddMinutes(-10)
} -MaxEvents 5 |
Format-List TimeCreated, Id, Message'
This checks the Windows Security Event Log.
ID 4625 is a failed login attempt.

I started to analyze the output:
1. Status 0xC000006D - authentication failed because of invalid credentials.
2. SubStatus 0xC0000064 - specified user does not exist.
3. Source Network Address ::1  - IPV6 loopback address, this means the authentication attempt happened on the local machine.
The analyzed information matches the technique used to simulate authentication failure.



After analyzing these details locally, I could also see that an alert has been created in Wazuh as well.
Next, I wanted to setup a possible brute force detection alert by creating a rule for repeated authentication attemps in a short time span.

Creating the custom rule:

Ran: 'sudo nano /var/ossec/etc/rules/local_rules.xml' and added the custom rule

'<group name="soc_lab,windows,authentication,">

  <rule id="676769" level="10" frequency="3" timeframe="60">
    <if_matched_sid>60122</if_matched_sid>

    <description>SOC Lab: Multiple failed windows logon attempts detected</description>

    <mitre>
      <id>T1110</id>
    </mitre>

    <group>authentication_failed,brute_force,</group>
  </rule>

</group>'


The following XML snippet identifies the custom rule via ID, assign a severity level, the frequency to define the thershold,
timeframe in which 3 failed login attempts must be detected, sid 60122 maps to windows security event id 4625, both represent failed authentication,
MITRE T1110 - technique listed in the MITRE ATT&CK framework.

After this, I ran the previous 'runas' command the separate to trigger the alert.
I confirmed the alert in the Wazuh dashboard.




A real threat alert of this type would be analyzed in the following way:

Affected Endpoint: windows-lab-endpoint
Detection Source: Wazuh SIEM
Custom Rule: 676769
Alert Severity: Level 10
MITRE ATT&CK: T1110 — Brute Force
Investigation Status: Closed — Authorized Test Activity

Initial assessment:
Wazuh generated a high severity alert for failed authentication attempts on the windows endpoint.
This activity could suggest a brute force attack.
The objective was to determine which account was involved in the possible attack, source of activity,
and whether a genuine threat was present.

Evidence analysis:
1. The source ip was ::1 an IPV6 loopback address, meaning the authentication event occured on the local machine.
2. Target account did not exist, confirmed via 'Status: 0xC000006D' and 'SubStatus: 0xC0000064' returned messages during investigation.
3. 3 failed 'runas' commands were used intentionally to simulate an attack and make sure the custom alert was working.
4. The activity did not involve compromising an account or obtaining unauthorized access.

MITRE ATT&CK:
Tactic: Credential Access
Technique: Brute Force
Technique ID:  T110

Brute Force attacks require repeated authentication attempts with the purpose of obtaining
valid credentials and accessing the account/resource.
The simulation generated repeated failed authentication attempts, which relates to this technique.

Final answer:
Benign true positive. No harm was intended by the use of this command. The scope of the test was to purely test the custom alert rule.
    The evidence:
        1. Repeated authentication failures occurred.
        2. The specified account did not exist.
        3. The observed source was localhost.
        4. Wazuh correctly generated the correlation alert.
        5. The activity was authorized.
        6. No account compromise was identified.
        
        

Risk assessment:
Asset: Windows endpoint and local user accounts.
Threat: Unauthorized user attempting to obtain valid credentials.
Potential Weakness: Weak passwords and insufficient authentication controls.
Potential Impact: Unauthorized access, data leaks, and possible privilege escalation.
Detection Control: Windows Security auditing
Monitoring Control: Wazuh SIEM
Detection ID: 676769
MITRE ATT&CK: T1110


Gap Analysis:
The lab has demonstrated that we have: Windows authentication auditing, security event collection, failed login detection.
baseline detection rule for brute force attacks, detailed information on alerts, SOC specialist.

To reach a higher standard of security an organization would need: strong password requirements, MFA, rate-limiting for authentication attempts,
Security awareness amongst employees and thorough incident-response procedures.


An inherent risk score for a system without MFA, weak passwords, no rate-limiting and no security awareness would be 25.
The likelihood of an attack happening and succeeding is 5 and impact would be 5 as well. 
Systems that are protected with weak passwords, no MFA and rate-limiting would be an easy target and the impact of an account takeover
could be detrimental for an organization.

Residual risk score after the aforementioned security updates would be .
the likelyhood of a brute force attack happening or even succeeding in a system with MFA, rate-limiting, strong passwords and security awareness, with a dedicated monitoring team is 1
the impact of a successful undetected brute force attack would still be detrimental to an organization, with the score being 5.










