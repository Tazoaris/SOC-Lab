We can navigate to Threat hunting -> Events, where we can see the alerts sorted by our desired timeframe (by default 24 hours).

On this page we can add various filters to narrow down our search or investigation for something specific.

On the bottom of the page, we are presented with a table, where the fields act as the primary source of information, which we can later filter, or add more fields.

rule.id - Which Wazuh detection rule triggered.
rule.description - Why the alert was generated.
rule.level - Severity assigned by the rule.
agent.name - Which monitored machine generated the event.
timestamp - When the event occurred.


As a test run, I've decided to investigate one of the alerts that was executed due to a First time user executing sudo.

This alert is:
Timestamp: Nov 19, 2026 @ 00:58:00.859
agent.name: soc-ubuntu-server
rule.description: First time user executed sudo.
rule.level: 4
rule.id: 5403
data.command: /usr/bin/systemctl status wazuh-manager wazuh-indexer wazuh-dashboard filebeat --no-pager

We can also open the further details page of this alert to gain access to further context.

In short, on this page we can see the agent id, name, what command they ran, with what permissions, from which directory, the name of the user, location of the full log.
More interesting part of this log that has caught my attention is the SIEM maps the alert to MITRE ATT&CK Framework.
In this case, the alert flags this activity as Privilege Escalation, Defense Evasion, as per the MITRE ATT&CK Framework.

Conclusion:
In this case, Wazuh correctly detected the first observed use of sudo by a user. And alerted the SOC analyst. The server has a NAT adapter which provides
outbound internet connectivity and the default NAT configuration generally prevents unwanted inbound traffic, of course every threat vector is not eliminated here, however
since I'm the one who ran this command and the command only checked the status of these services, there are no threats at this time.

Lessons Learned:
1. Security alerts require contextual investigation before being classified as malicious or benign.
2. Detection rules identify suspicious or security-relevant behaviors, not necessarily confirmed attacks.
3. MITRE ATT&CK mappings helps us understand how observed anomalies/threats relate to potential attack methods.
4. Legitimate administrative actions can generate security alerts.
5. Understanding normal system behavior is essential for identifying genuine security incidents.
