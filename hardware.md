# Home Lab Hardware

## Overview

My home lab runs on a dedicated Ubuntu Linux server. I originally built this system to host multiplayer game servers for myself and my friends. I have since expanded it to practice Linux administration, Docker container management, networking, and infrastructure monitoring.

## Hardware Specifications

| Component | Specification |
|---|---|
| Processor | Intel Core i7-7700K |
| CPU Cores | 4 physical cores |
| CPU Threads | 8 logical threads |
| Base Clock Speed | 4.20 GHz |
| Maximum Clock Speed | 4.50 GHz |
| Memory | Approximately 64 GB RAM (62 GiB reported by Linux) |
| Storage | Samsung SSD 980 1TB NVMe |
| Storage Capacity | 931.5 GiB reported by Linux |
| Architecture | x86_64 |
| Virtualization Support | Intel VT-x |
| Operating System | Ubuntu Linux |

## Memory and Storage

The server has approximately 64 GB of installed memory and an 8 GiB swap configuration.

The Samsung SSD 980 NVMe drive provides approximately 931.5 GiB of total storage capacity before accounting for partitions and filesystems.

## Server Workloads

### Game Server Hosting

My home lab currently has two game servers configured through AMP:

- Minecraft (Forge 1.20.1 with 355 mods)
- Palworld
- AMP for game server management

Both game server applications are currently stopped, although their AMP Docker containers remain running.

I previously hosted an Enshrouded server, but that instance has since been deleted.

### Infrastructure Management

- Docker
- Portainer
- Webmin
- Tailscale

### Infrastructure Monitoring

- Prometheus
- Grafana
- Node Exporter
- cAdvisor

## Resource Monitoring

I use Prometheus and Grafana to monitor system and container performance.

My monitoring dashboards display information such as CPU usage, memory consumption, network traffic, and container uptime.

This helps me observe how applications use server resources and provides opportunities to practice troubleshooting.

## Future Improvements

I plan to continue expanding my home lab by learning more about virtualization, system administration, monitoring, and security.

My processor supports Intel VT-x virtualization, which may allow me to experiment with virtual machines in the future.
