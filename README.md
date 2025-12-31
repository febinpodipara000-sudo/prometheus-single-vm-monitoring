Prometheus Single VM Monitoring Project

Overview: 
This project demonstrates setting up prometheus monitoring on a single ubutnu vm using node exporter and grafana.

Architecture: 
Node exporter runs on the same server and exposes system metrics. Prometheus scrapes these matrics and Grafana visualizes them.

Tools used: 
Prometheus
Node Exporter
Grafana
Ubuntu Linux OS

Metrics Monitored:
CPU
Memory
Disk Utilization
Network traffic

Screenshots:
Screenshots are available in the screenshot directory

Alerts:
Basic aler rules are configured to monitor high resource usage.

Production note:
In production multiple servers can be monitored by deploying node exporter on each host. 
