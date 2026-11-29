This part of the project aimed to add a centralized monitoring infrastructure to the SOC lab using Grafana and Prometheus.
Prometheus collects system metrics through Node Exporter and Grafana provides a visual analysis of it.



Data Flow:

1. Node Exporter exposes Linux metrics on each monitored system over HTTP on TCP port `9100`.
2. Prometheus on the physical host periodically scrapes `localhost:9100` and `192.168.56.100:9100`.
3. Prometheus stores time-series metrics locally and provides a query endpoint on TCP port `9090`.
4. Grafana connects to Prometheus at `http://localhost:9090` and displays the collected data through its local web interface on TCP port `3000`.






1. Node Exporter on the Physical Ubuntu Host
Node Exporter was installed through the Ubuntu package manager and started as a systemd service. Its `/metrics` endpoint exposes machine-readable measurements such as memory availability, CPU time, filesystem capacity, and network counters.


2. Prometheus on the Physical Ubuntu Host
Prometheus was installed and configured to scrape the local Node Exporter. The `ubuntu-host` target appeared as `UP` in the Prometheus Targets interface, confirming successful scraping.


3. Node Exporter on the Wazuh Ubuntu Server VM
Node Exporter was installed on the existing Wazuh VM. For the VM, the exporter was configured for the host-only address `192.168.56.100:9100`, keeping the planned scrape path within the VirtualBox host-only network.
The physical host was able to retrieve the VM's exported metrics, and Prometheus was configured to scrape this endpoint under the job name `wazuh-server`.


4. Prometheus Scrape Configuration
The following excerpt documents the two relevant targets. Other existing Prometheus jobs and settings are omitted.

```
scrape_configs:
  - job_name: 'ubuntu-host'
    static_configs:
      - targets: ['localhost:9100']

  - job_name: 'wazuh-server'
    scrape_interval: 30s
    static_configs:
      - targets: ['192.168.56.100:9100']
```

The configuration was applied, and both `ubuntu-host` and `wazuh-server` were reported as `UP` in Prometheus. The `UP` metric measures successful target scraping; it is not a complete health check for the monitored OS or Wazuh application.



5. Grafana on the Physical Ubuntu Host
Grafana was installed directly on the Ubuntu host and accessed through its local web interface. The configuration was adjusted to restrict access to localhost (`127.0.0.1:3000`). Grafana was then connected to the existing Prometheus instance using the Prometheus data-source URL `http://localhost:9090`.
A dashboard was created with time-series resource graphs and a stat visualization for target availability. The screenshot of the completed dashboard shows the two Linux systems plotted in the same interface.





The queries shown here represent the dashboard's monitoring logic.


Available RAM

```promql
node_memory_MemAvailable_bytes{job=~"ubuntu-host|wazuh-server"} / 1024^3
```


CPU Utilization

```
100 * (1 - avg by (job) (
  rate(node_cpu_seconds_total{job=~"ubuntu-host|wazuh-server",mode="idle"}[5m])
))
```


Ram Utilization

```
100 * (
  1 -
  node_memory_MemAvailable_bytes{job=~"ubuntu-host|wazuh-server"}
  /
  node_memory_MemTotal_bytes{job=~"ubuntu-host|wazuh-server"}
)
```


Disk Utilization

```
100 * (
  1 -
  node_filesystem_avail_bytes{job=~"ubuntu-host|wazuh-server",mountpoint="/"}
  /
  node_filesystem_size_bytes{job=~"ubuntu-host|wazuh-server",mountpoint="/"}
)
```


Network Incoming Traffic

```
sum by (job) (
  rate(node_network_receive_bytes_total{job=~"ubuntu-host|wazuh-server",device!="lo"}[5m])
)
```



Network Outgoing Traffic

```
sum by (job) (
  rate(node_network_transmit_bytes_total{job=~"ubuntu-host|wazuh-server",device!="lo"}[5m])
)
```


Availability

```promql
up{job=~"ubuntu-host|wazuh-server"}
```

- `1`: Prometheus successfully scraped the target.
- `0`: The target scrape failed.





Results:

- Prometheus reported both Linux targets as `UP`.
- Grafana displayed metrics for `ubuntu-host` and `wazuh-server`.
- CPU, RAM, disk utilization, network throughput, and availability panels were visible and populated.
- The first captured dashboard used a broad time range, causing the recently collected samples to appear compressed into a narrow portion of each graph. A shorter range (such as the last 15–30 minutes) improves readability during testing.
- The snapshot suggested relatively high root filesystem usage on the Ubuntu host (around 79% at that moment). Treat this as an approximate point-in-time visual reading, not a sustained trend or a confirmed capacity incident.
- Network-series legends and some panel labels initially displayed detailed metric labels; readable job-based legends were recommended for the published dashboard.

These results establish that the metrics pipeline and visualizations worked for the two Linux systems.




A functional Grafana-Prometheus monitoring pipeline was deployed for the Ubuntu physical host and Wazuh Ubuntu Server VM. Both targets were scraped successfully, and the dashboard visualized key operating-system resource and availability metrics. The project complements the existing Wazuh SOC lab by providing operational context for the systems that support security monitoring.
