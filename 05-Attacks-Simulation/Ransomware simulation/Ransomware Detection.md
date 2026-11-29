This was a demonstration of a ransomware attack, however no malicious ransomware script has been executed.
I took the simple behaviour of a ransomware attack - rapid modification of multiple files, created a custom rule for Wazuh and mapped it to possible ransomware attack.


The Windows Wazuh Agent monitored `C:\SOC-Lab\FIM-Test` and `C:\SOC-Lab\FIM-Test\Ransomware-Simulation`, which contained 20 disposable text files.

The trigger for this alert was a powershell command:
`$lab = "C:\SOC-Lab\FIM-Test\Ransomware-Simulation"
Get-ChildItem $lab -Filter "*.txt" -File | ForEach-Object {
    Add-Content -Path $_.FullName -Value "SIMULATED MASS FILE MODIFICATION"
}`

This command changed the contents of the text files in quick succession. Individual alerts were produced.
Appending text to the files only changed their file-integrity values, this only aims to mimic the nature of ransomware attacks.


If these alerts occured on an actual business endpoint, the analyst would have to look at which directories and files were changed, whether the tiemframe for these events was extremely short,
if other signs such as suspicious powershell activity is present, ransom-note creation or users/employees reporting inaccessible files.
