# Ubuntu Home Lab

## About This Project

This repository documents my personal Ubuntu Linux home lab. I originally built the server to host multiplayer games for myself and my friends. Over time, I started using it to gain hands-on experience with Linux administration, Docker, networking, and infrastructure monitoring.

I used AI assistance and online resources to help configure several services. My goal is to better understand these technologies, improve my troubleshooting skills, and document what I learn.

## Project Documentation

This repository documents the configuration, management, and monitoring of my Ubuntu Linux home lab.

The documentation is organized into the following sections:

| Documentation | Description |
|---|---|
| [Hardware](hardware.md) | Server hardware specifications, CPU, RAM, and storage. |
| [Ubuntu Setup](ubuntu-setup.md) | Ubuntu installation and operating system configuration. |
| [Docker and Portainer](docker-portainer.md) | Container management using Docker and Portainer. |
| [Monitoring](monitoring.md) | Prometheus, Grafana, cAdvisor, and Node Exporter monitoring. |
| [Game Servers](game-servers.md) | AMP configuration, Minecraft, and Palworld server management. |
| [Networking and Security](networking-security.md) | Network configuration, firewall rules, port forwarding, and Tailscale remote access. |

## Monitoring Dashboard Screenshots

### Minecraft AMP Container Monitoring

![Minecraft Monitoring Dashboard](screenshots/minecraft-monitoring.png)

### Ubuntu System Monitoring

![Ubuntu Monitoring Dashboard](screenshots/ubuntu-monitoring.png)

## Hardware

- **CPU:** Intel Core i7-7700K
- **RAM:** 64 GB
- **Storage:** Approximately 1 TB
- **Operating System:** Ubuntu Linux

## Technologies Used

- **Docker:** Runs applications in containers.
- **Portainer:** Provides a web interface for managing Docker containers.
- **AMP:** Manages dedicated multiplayer game servers.
- **Prometheus:** Collects and stores performance metrics.
- **Grafana:** Displays performance metrics through dashboards.
- **Node Exporter:** Provides Linux system metrics.
- **cAdvisor:** Provides Docker container metrics.
- **Tailscale:** Provides private remote access to the server.
- **Webmin:** Provides web-based Linux server administration.


## Game Servers

I use AMP (Application Management Panel) to manage dedicated multiplayer game servers.

### Currently Configured

- **Minecraft:** Forge 1.20.1, Forge 47.4.13, 355 mods
- **Palworld:** Dedicated server managed through AMP

Both game servers are currently stopped, although their AMP Docker containers remain running for management purposes.

### Previously Hosted

- **Enshrouded:** Previously hosted through AMP, but the server has since been deleted.

For additional information, see [Game Server Configuration](game-servers.md).

## Infrastructure Monitoring

I configured a monitoring stack using Docker, Prometheus, Grafana, Node Exporter, and cAdvisor.

My custom Minecraft monitoring dashboard displays:

- CPU usage
- RAM usage
- Incoming and outgoing network traffic
- Docker container uptime

I also use the Node Exporter Full dashboard to monitor the Ubuntu host.

## What I Want to Learn

- Linux system administration
- Docker container management
- Infrastructure monitoring and troubleshooting
- Networking and server security
- Backup and disaster recovery
- Automation and configuration management

## Future Improvements

- Configure Grafana alerts.
- Implement centralized logging.
- Document and test backup procedures.
- Learn how to troubleshoot monitoring services independently.
- Explore Windows Server and virtual machines.
- Practice Linux security hardening.

## Project Documentation

This repository will be updated as I document my existing setup, troubleshoot problems, and learn more about the technologies I'm using.
