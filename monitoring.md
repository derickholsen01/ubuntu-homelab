# Infrastructure Monitoring

## Overview

I configured an infrastructure monitoring environment on my Ubuntu Linux home lab using Docker, Prometheus, Grafana, Node Exporter, and cAdvisor.

The purpose of this project is to monitor the performance of my Ubuntu server and Docker containers while gaining hands-on experience with infrastructure monitoring.

I used AI-assisted guidance during the setup process and am documenting the configuration to better understand how the services work together.

## Monitoring Technologies

| Technology | Purpose |
|---|---|
| Prometheus | Collects and stores performance metrics |
| Grafana | Visualizes metrics through dashboards |
| Node Exporter | Provides Linux host performance metrics |
| cAdvisor | Provides Docker container performance metrics |
| Docker | Runs the monitoring services in containers |
| Portainer | Manages the monitoring stack through a web interface |

## Monitoring Architecture

The monitoring environment uses the following data flow:

```text
Ubuntu Linux Host
       |
       +---- Node Exporter
       |          |
       |          v
       |      Prometheus
       |          ^
       +---- cAdvisor
                  |
                  v
             Prometheus
                  |
                  v
               Grafana
                  |
                  v
          Monitoring Dashboards
```

Node Exporter provides metrics about the Ubuntu host, while cAdvisor provides metrics about Docker containers.

Prometheus collects these metrics and stores them.

Grafana connects to Prometheus as a data source and displays the metrics through dashboards.

## Prometheus Configuration

Prometheus is configured to collect metrics every 15 seconds.

The configuration file is located at:

`/opt/monitoring/prometheus.yml`

### Configuration

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['prometheus:9090']

  - job_name: 'node-exporter'
    static_configs:
      - targets: ['node-exporter:9100']

  - job_name: 'cadvisor'
    static_configs:
      - targets: ['cadvisor:8080']
```

### Monitoring Targets

| Target | Port | Status During Verification |
|---|---|---|
| Prometheus | 9090 | UP |
| Node Exporter | 9100 | UP |
| cAdvisor | 8080 | UP |

All three monitoring targets were successfully collecting metrics when I verified the configuration.

## Data Retention

Prometheus uses the following startup arguments:

```text
--storage.tsdb.retention.time=30d
--storage.tsdb.retention.size=5GB
```

These settings configure Prometheus to retain metrics for up to 30 days, subject to a 5 GB size limit.

The oldest data may be deleted sooner if the size limit is reached.

## Grafana Dashboards

I use Grafana to visualize the metrics collected by Prometheus.

My monitoring environment includes the Node Exporter Full dashboard and a custom dashboard for monitoring my Minecraft AMP Docker container.

### Node Exporter Full

The Node Exporter Full dashboard displays performance metrics from my Ubuntu host, including:

- CPU usage
- Memory utilization
- Filesystem and disk usage
- Network traffic
- System uptime

### Minecraft AMP Container Monitoring

I created a custom Grafana dashboard to monitor the Docker container used by my Minecraft AMP instance.

The dashboard includes four panels:

1. **Memory Usage:** Displays memory consumed by the AMP Docker container.
2. **CPU Usage:** Displays the container's CPU utilization.
3. **Network Traffic:** Displays incoming and outgoing network traffic.
4. **Container Uptime:** Displays how long the Docker container has been running.

The dashboard uses metrics collected by cAdvisor and stored in Prometheus.

It is configured to refresh every 30 seconds.

**Important:** This dashboard monitors the AMP Docker container rather than the Minecraft game server process directly.

The AMP container can remain running even when Minecraft is stopped. Therefore, container uptime does not necessarily represent Minecraft game server uptime.

When Minecraft is running, its resource consumption contributes to the overall Docker container metrics.

## Dashboard Screenshots

### Minecraft AMP Container Monitoring

The following screenshot shows my custom Grafana dashboard for monitoring the Minecraft AMP container.

![Minecraft AMP Container Monitoring Dashboard](screenshots/minecraft-monitoring.png)

### Ubuntu System Monitoring

The following screenshot shows the Node Exporter Full dashboard used to monitor my Ubuntu server.

![Ubuntu System Monitoring Dashboard](screenshots/ubuntu-monitoring.png)

## Example PromQL Queries

### Minecraft Memory Usage

```promql
container_memory_working_set_bytes{name="AMP_DerickserverFor01"} / 1024 / 1024 / 1024
```

Converts the Minecraft container's memory working set from bytes to GiB.

### Minecraft CPU Usage

```promql
rate(container_cpu_usage_seconds_total{name="AMP_DerickserverFor01"}[5m]) * 100
```

Calculates average CPU usage over a five-minute window, expressed as a percentage of one logical CPU.

### Incoming Network Traffic

```promql
sum(rate(container_network_receive_bytes_total{name="AMP_DerickserverFor01"}[5m]))
```

Calculates the average incoming network traffic rate in bytes per second.

### Outgoing Network Traffic

```promql
sum(rate(container_network_transmit_bytes_total{name="AMP_DerickserverFor01"}[5m]))
```

Calculates the average outgoing network traffic rate in bytes per second.

### Container Uptime

```promql
time() - container_start_time_seconds{name="AMP_DerickserverFor01"}
```

Calculates the elapsed time since the Docker container started.

This measures container uptime, which may differ from the uptime of the Minecraft application running inside the container.

## Verification Commands

### Check Running Monitoring Containers

```bash
sudo docker ps --filter "name=prometheus" --filter "name=grafana" --filter "name=node-exporter" --filter "name=cadvisor"
```

### Check Prometheus Targets

```bash
sudo docker exec prometheus wget -qO- http://localhost:9090/api/v1/targets
```

### Check Prometheus Retention Settings

```bash
sudo docker inspect prometheus --format '{{json .Config.Cmd}}'
```

## Troubleshooting Experience

While verifying the monitoring environment, I initially entered an incorrect Prometheus API endpoint:

`/api/vl/targets`

This returned an HTTP 404 error.

I corrected the endpoint to:

`/api/v1/targets`

After correcting the URL, Prometheus returned a successful response showing all three monitoring targets as UP.

I also previously imported an older Docker monitoring dashboard that displayed `N/A` for several metrics. I created a custom Minecraft monitoring dashboard using queries that worked with my available cAdvisor metrics.

## What I Learned

Through this project, I gained hands-on experience with:

- Deploying containerized monitoring services.
- Configuring Prometheus metric collection.
- Connecting Grafana to a Prometheus data source.
- Creating custom Grafana dashboards.
- Using PromQL to query performance metrics.
- Verifying monitoring target health.
- Troubleshooting configuration and query issues.

I am continuing to study these technologies so I can better understand their configuration and troubleshoot them independently.

## Future Improvements

- Configure Grafana alerting.
- Add centralized logging.
- Monitor additional game servers.
- Practice troubleshooting unavailable monitoring targets.
- Document backup and recovery procedures.
