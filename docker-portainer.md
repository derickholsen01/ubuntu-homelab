# Docker and Portainer Configuration

## Overview

I use Docker on my Ubuntu Linux home lab to run multiplayer game servers and infrastructure monitoring services.

Docker allows applications to run inside containers, while Portainer provides a web-based interface for managing containers, images, networks, volumes, and application stacks.

I used AI-assisted guidance while setting up several of these services and am documenting the configuration to improve my understanding of container management.

## Docker Installation

| Component | Version |
|---|---|
| Docker Engine | 29.10.1 |
| Docker Compose | v5.8.1 |
| Operating System | Ubuntu 24.04.5 LTS |

Docker Compose allows multiple related containers to be defined and managed using YAML configuration files.

## Running Containers

The following containers were running when I verified my Docker environment:

| Container | Purpose |
|---|---|
| AMP_DerickserverFor01 | AMP container for Minecraft (game server stopped) |
| AMP_Plaworldmod01 | AMP container for Palworld (game server stopped) |
| prometheus | Metrics collection and storage |
| grafana | Monitoring dashboards |
| node-exporter | Linux host metrics |
| cadvisor | Docker container metrics |
| portainer | Docker management interface |

These containers run alongside one another on the same Ubuntu host.

## AMP Game Server Containers

I use Docker and AMP (Application Management Panel) to manage my dedicated multiplayer game servers.

Currently, I have two AMP game server containers configured:

| Container | Game | Docker Image | Game Server Status |
|---|---|---|---|
| AMP_DerickserverFor01 | Minecraft | cubecoders/ampbase:java | Stopped |
| AMP_Plaworldmod01 | Palworld | cubecoders/ampbase:wine-stable | Stopped |

Both AMP Docker containers remain running even when the actual game server applications are stopped.

This allows me to manage the game server instances through AMP without restarting the Docker containers.

### Container Status vs. Game Server Status

One important concept I learned is that a running Docker container does not necessarily mean the game server application inside it is running.

For example, when I checked my Minecraft container using:

```bash
sudo docker stats --no-stream
```

The Minecraft AMP container was using approximately 352.7 MiB of RAM while the Minecraft game server was stopped.

This helped me understand the difference between Docker container resource usage and actual game server resource usage.

For more information, see [Game Server Configuration](game-servers.md).

## Portainer

I use Portainer Community Edition to manage my Docker environment through a web browser.

Portainer allows me to:

- View running and stopped containers.
- Inspect container status and logs.
- Manage Docker images.
- View Docker networks and volumes.
- Deploy and manage application stacks.

My monitoring services were deployed together as a Docker Compose stack using Portainer.

## Docker Networks

The following networks were identified:

| Network | Driver |
|---|---|
| bridge | bridge |
| host | host |
| monitoring_monitoring | bridge |
| none | null |

The `monitoring_monitoring` network was created for my monitoring stack.

This network allows monitoring services to communicate using Docker networking.

For example, Grafana can communicate with Prometheus using the service address `http://prometheus:9090`.

## Docker Volumes

The following Docker volumes were identified:

| Volume | Purpose |
|---|---|
| monitoring_grafana_data | Persistent Grafana data |
| monitoring_prometheus_data | Persistent Prometheus metrics |
| portainer_data | Persistent Portainer data |

Docker volumes allow application data to remain available when containers are recreated, provided the volumes are preserved.

## Infrastructure Monitoring

My monitoring stack contains four containers:

1. Prometheus
2. Grafana
3. Node Exporter
4. cAdvisor

Prometheus collects metrics from Node Exporter and cAdvisor.

Grafana queries Prometheus and displays the collected information through dashboards.

## Commands Used

### Check Docker Version

`docker --version`

Displays the installed Docker version.

### Check Docker Compose Version

`docker compose version`

Displays the installed Docker Compose version.

### List Running Containers

`sudo docker ps`

Displays currently running containers, including their status, images, and published ports.

### List Docker Networks

`sudo docker network ls`

Displays available Docker networks.

### List Docker Volumes

`sudo docker volume ls`

Displays Docker volumes used for persistent storage.

## What I Learned

While setting up and documenting Docker, I gained experience working with containers, networks, volumes, and Docker Compose.

I also learned how Portainer can simplify container management through a graphical interface.

My next goal is to become more comfortable managing and troubleshooting Docker services independently.
