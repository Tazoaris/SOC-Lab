After finishing the Host-only network configuration, I connected to 192.168.56.100, where the Wazuh dashboard is locally hosted.
However, after a bit of loading, there was an error: "Something went wrong

Setup lifecycle of "securityDashboards" plugin wasn't completed in 30sec.
Consider disabling the plugin and re-start."

Possible reasons:
1. I've allocated 2 cores and ~4.3GiB RAM to the ubuntu server virtual machine, while the host machine only has 8GB RAM. Scarce resources may be causing conflicts. Problem could be fixed by
   freeing up resources on the host machine as well, since I'm trying to connect to Wazuh dashboard from there and scarce resources might be causing issues with the browser session.
2. Indexer may not have been fully initialized. The Wazuh Dashboard depends on the Indexer. Problem could be fixed by restarting the service.
3. The Dashboard may be unable to complete a request to the Indexer because of a timeout, configuration issue, or authentication problem. Double checked the network adapter configuration and
   ran 'ip -br addr' again in the Ubuntu Server. Everything seemed to be in order.

Commands:

1. Ran: 'free -h' in the VM, around 1.7Ki was free in the memory and the swap only used 24Ki. Not ideal but workable.
2. Ran: "btop" on my host OS, 6,6Gi was in use while 7.71Gi is available. To improve performance, I closed extra apps and browser tabs, which definitely did improve overall performance.
3. Ran: sudo systemctl status wazuh-indexer. The service was up and running. Process communication should be possible.
4. Ran: sudo ss -tlnp | grep ':9200' Wazuh Indexer uses port 9200 for its REST API. This command checks if the Indexer is listening for connections. This wouldn't prove that the indexer is fully healthy,
        however still should be tried as a connectivity check.

Fix:
From the Host OS's Firefox browser session, I attempted to use the "Clear your session" function and this fixed the dashboard and I was directed to the login screen.
This suggests that the browser's stored session state was a part of the error. While no definitive reason has been established for this issue, there's no need to modify any configurations in the Wazuh SIEM.

Conclusion

The Wazuh Dashboard initially displayed a securityDashboards plugin initialization timeout.

During the investigation, I verified that:

The virtual machine had approximately 1.7 GiB of available RAM.

Swap usage was negligible.

The Wazuh Indexer service was running.

The Indexer's REST API was listening on port 9200.

The Dashboard was responding to HTTP requests.

The host-only network provided access to the Dashboard.


Final status: RESOLVED

The Wazuh Dashboard is now accessible from the physical Ubuntu host at:

https://192.168.56.100

The administrator can successfully authenticate and access the SIEM interface.
