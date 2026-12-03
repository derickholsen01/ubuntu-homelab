# Game Server Hosting with AMP

## Project Overview

I use my Ubuntu Linux home lab to host dedicated multiplayer game servers for myself and my friends.

I manage these servers using AMP (Application Management Panel), which provides a web-based interface for configuring, starting, stopping, and monitoring game server instances.

The game servers are hosted through AMP-managed Docker containers on my Ubuntu server.

I used AI-assisted guidance during parts of the setup and am documenting the environment to improve my understanding of Linux administration, Docker, and game server management.

## AMP Configuration

| Component | Configuration |
|---|---|
| Management Software | AMP (Application Management Panel) |
| AMP Version | Proteus v2.8.0.8 |
| Host Operating System | Ubuntu 24.04.5 LTS |
| Container Platform | Docker |
| Administration | AMP Web Interface |

AMP allows me to manage game server configurations and control individual game server instances.

## Current Game Server Status

I currently have Minecraft and Palworld configured through AMP, but neither game server application is running.

Their AMP Docker containers remain running so that the instances can be managed through AMP.

| Game Server | AMP Container Status | Game Server Status |
|---|---|---|
| Minecraft | Running | Stopped |
| Palworld | Running | Stopped |
| Enshrouded | Deleted | Not installed |

The statuses above reflect the environment at the time of documentation and may change when I start or stop a server.

## Minecraft Server

Minecraft is my primary game server, although it is not currently running.

### Minecraft Configuration

| Setting | Configuration |
|---|---|
| Minecraft Version | 1.20.1 |
| Server Software | Minecraft Forge |
| Forge Version | 47.4.13 |
| Java Version | JDK 25 |
| Installed Mods | 355 |
| Configured Memory Limit | 20 GB |
| Maximum Players | 20 |
| Docker Image | cubecoders/ampbase:java |
| Container Name | AMP_DerickserverFor01 |
| Game Server Status | Stopped |

### Minecraft Server Management

I use AMP to configure and manage my modded Minecraft server.

The server contains 355 mods, making resource monitoring important when the game server is active.

I created a custom Grafana dashboard to monitor the Minecraft AMP Docker container.

The dashboard displays:

- CPU usage
- Memory consumption
- Incoming and outgoing network traffic
- Docker container uptime

When Minecraft is stopped, the AMP container can still consume a small amount of CPU and memory.

### Docker Container vs. Game Server

One important concept I learned is that a running Docker container does not necessarily mean the game server application inside it is running.

For example, when I checked Docker statistics, the Minecraft AMP container was running while the Minecraft game server was stopped.

At that time, the container was using approximately 352.7 MiB of memory.

This helped me understand the difference between container resource usage and actual game server resource usage.

## Palworld Server

I also have a Palworld server configured through AMP.

| Setting | Configuration |
|---|---|
| Game | Palworld |
| Management Software | AMP |
| Docker Image | cubecoders/ampbase:wine-stable |
| Container Name | AMP_Plaworldmod01 |
| Game Server Status | Stopped |

The Palworld game server is not currently running, although its AMP Docker container remains active.

I can use AMP to start or stop the game server and manage its configuration.

## Previous Game Server

I previously hosted an Enshrouded server using AMP.

I have since deleted the Enshrouded instance, and its Docker container is no longer present.

## Docker Resource Monitoring

I use Docker commands to inspect container status and resource consumption.

### Example Resource Usage

The following measurements were recorded while both Minecraft and Palworld game servers were stopped.

| Container | CPU Usage | Memory Usage |
|---|---|---|
| Minecraft AMP | 2.08% | 352.7 MiB |
| Palworld AMP | 1.80% | 331.2 MiB |

These values represent the resource usage of the AMP containers while their game server applications were stopped.

Resource usage will likely increase when the game servers are started and players connect.

## Networking

I use my home network and router port forwarding to allow friends to connect when my game servers are running.

I also use Tailscale for private remote access to my home lab.

For security reasons, this public repository does not include my public IP address, credentials, or sensitive management access details.

## Commands Used

### List All Docker Containers

```bash
sudo docker ps -a
```

Displays both running and stopped Docker containers.

### Check Container Resource Usage

```bash
sudo docker stats --no-stream
```

Displays a snapshot of CPU usage, memory consumption, network I/O, and other container statistics.

### Check Running Containers

```bash
sudo docker ps
```

Displays currently running Docker containers.

## What I Learned

Through hosting and managing game servers, I have gained experience with:

- Managing game server instances through AMP.
- Working with Docker containers.
- Configuring game server settings.
- Observing CPU and memory usage.
- Understanding the difference between container uptime and application uptime.
- Managing multiplayer server connectivity.
- Using monitoring tools to observe server performance.

I am continuing to learn how these technologies work and how to troubleshoot problems more independently.

## Future Improvements

- Practice troubleshooting Minecraft server performance issues.
- Compare resource usage when game servers are stopped versus running.
- Monitor resource usage while players are connected.
- Document and test game server backup procedures.
- Learn more about Docker networking and container resource limits.
- Improve my understanding of Linux server security.
