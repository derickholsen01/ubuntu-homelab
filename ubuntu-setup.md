# Ubuntu Linux Server Configuration

## Overview

My home lab runs Ubuntu 24.04.5 LTS. I use Ubuntu to host multiplayer game servers and practice Linux system administration, Docker container management, networking, and infrastructure monitoring.

Although my system is configured with the graphical boot target, I frequently use the command-line interface (CLI) to manage the server.

I also use web-based administration tools such as Webmin and Portainer.

## Operating System Information

| Component | Configuration |
|---|---|
| Operating System | Ubuntu 24.04.5 LTS |
| Release | 24.04 |
| Codename | Noble Numbat |
| Linux Kernel | 6.8.0-151-generic |
| Architecture | x86_64 |
| Default Boot Target | graphical.target |

## Storage Configuration

The server uses a Samsung SSD 980 1TB NVMe drive.

The root filesystem is configured with the ext4 filesystem.

| Component | Value |
|---|---|
| Root Partition | /dev/nvme0n1p2 |
| Filesystem | ext4 |
| Total Filesystem Capacity | 915 GiB |
| Used Storage | 85 GiB |
| Available Storage | 784 GiB |
| Storage Utilization | 10% |

These storage values represent a snapshot of the system and will change as applications and services use additional space.

## System Administration

I use several methods to administer the Ubuntu server.

### Command-Line Interface

I frequently use the Linux terminal to run commands, inspect system information, and manage server configurations.

### Webmin

Webmin provides a browser-based interface for administering the Ubuntu server.

### Portainer

Portainer provides a web-based interface for managing Docker containers and application stacks.

### Remote Access

I use Tailscale to provide private remote connectivity to my home lab.

## Commands Used to Verify the System

### Check Ubuntu Version

`lsb_release -a`

Displays the installed Ubuntu distribution, release number, and codename.

### Check Linux Kernel

`uname -r`

Displays the currently running Linux kernel version.

### Check System Uptime

`uptime -p`

Displays how long the system has been running since its last reboot.

### Check Filesystem Usage

`df -hT /`

Displays the root filesystem type, capacity, used space, and available space.

### Check Default Boot Target

`systemctl get-default`

Displays the default systemd target configured for startup.

## What I Learned

While documenting my Ubuntu installation, I learned how to identify the operating system version, Linux kernel, filesystem configuration, and default boot target.

I also learned that the graphical boot target does not prevent command-line administration and does not necessarily mean a desktop environment is running.

These commands provide useful information when troubleshooting or maintaining a Linux server.
