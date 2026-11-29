Installing Wazuh and Connectivity Checks:
sudo curl -I https://packages.wazuh.com

This checks the headers.

Response:
HTTP/2 403
server: AmazonS3
x-cache: Error from cloudfront

Cause:
https://packages.wazuh.com is the root of Wazuh's package hosting infrastructure.
The server is hosted behind Amazon CloudFront, a Content Delivery Network(CDN), ensuring optimal
geographical positioning of the servers for promptly delivering requested files to a specific address.

This is the root domain of Wazuh. Repositories are hosted in cloud storage buckets and directory listing
is disabled by default for security reasons.
There is no public index page at the root domain, therefore the curl request returns http error code 403 - Access Denied

Current info:
The domain exists, Ubuntu Server can resolve it, no network issues on client side, HTTP connection can be established and the HTTP 403 error code was returned.
Requested page isn't publicly accessible due to directory listing being disabled.


Installation:

Run: 'curl -fL -o wazuh-install.sh https://packages.wazuh.com/4.14/wazuh-install.sh'

To download the package, instead of requesting the root domain, a specific file needs to be requested, the new address 'https://packages.wazuh.com/4.14/wazuh-install.sh'
points directly to the installation script.

Commands:
    curl -> Command-line tool for transferring data
    -f -> Fail on HTTP errors
    -L -> Follow HTTP redirects
    -o -> Save the downloaded content to a file
    
Terminal confirmed: 100 210.3k - approximately 210.3 kb was successfully downloaded

Run: 'ls -lh wazuh-install.sh'
Output: -rw-rw-r-- 1 tazo tazo 211K Nov 18 15:33 wazuh-install.sh

Confirmed: File exists, read+write permissions for User and Group tazo, Read only for others, size 211kb.

Run: 'file wazuh-install.sh'
Output: Bourne-Again shell script, ASCII text executable

Run: 'sudo bash ~/wazuh-install.sh -a'
Installed wazuh SIEM.

Run: 'sudo systemctl status wazuh-manager wazuh-indexer wazuh-dashboard filebeat --no-pager'
Displays the current status of services: wazuh-manager, wazuh-indexer, wazuh-dashboard, and filebeat. "--no-pager" outputs the message directly into the terminal.

Confirmed: File has been identified as a bash script, checksums have been compared and validated. Sucessfully downloaded and installed the Wazuh SIEM.

