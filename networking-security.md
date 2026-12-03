# Networking and Security Configuration

## Project Overview

My Ubuntu home lab uses a combination of local networking, Docker networking, firewall rules, and Tailscale to support game server hosting and remote administration.

This project has helped me gain practical experience with Linux networking, firewall configuration, port forwarding, and remote access.

I used AI-assisted guidance during parts of the setup and documentation process while continuing to learn how these technologies work.

## Home Network Configuration

My Ubuntu server connects to my home network through a wired Ethernet connection.

| Component | Configuration |
|---|---|
| Router | Netgear Nighthawk |
| Primary Connection | Ethernet |
| Network Configuration | Private IPv4 LAN |
| Default Gateway | Home Router |
| Container Networking | Docker Bridge Networks |
| Remote Access | Tailscale |

The Ubuntu server uses a private IP address on my home network.

The router acts as the default gateway and provides connectivity to external networks.

For security reasons, specific network addresses are not included in this public documentation.

## Docker Networking

Docker creates virtual network interfaces that allow containers to communicate with each other and with external networks.

My environment includes:

- Docker's default bridge network.
- A custom Docker bridge network used by monitoring services.
- Virtual Ethernet interfaces connecting containers to Docker networks.

Docker also creates networking and firewall rules to manage traffic between containers and the host.

## Remote Access with Tailscale

I use Tailscale to remotely access my Ubuntu home lab.

Tailscale provides encrypted connectivity between authorized devices through a private network.

My Tailscale configuration includes my Ubuntu server and personal devices.

This allows me to access supported management services remotely without requiring direct public port forwarding for those services.

My Ubuntu server is also configured to advertise Tailscale exit-node capability.

## Ubuntu Firewall Configuration

I use UFW (Uncomplicated Firewall) to manage firewall rules on my Ubuntu server.

### Firewall Settings

| Setting | Configuration |
|---|---|
| Firewall | UFW |
| Status | Active |
| Default Incoming Policy | Deny |
| Default Outgoing Policy | Allow |
| Default Routed Policy | Deny |
| Logging | Enabled (Low) |
| IPv4 Rules | Configured |
| IPv6 Rules | Configured |

UFW blocks incoming traffic by default unless an allow rule permits it.

Exceptions are configured for certain services, including game server connectivity and administration.

Some existing rules allow traffic from any source, so firewall rule review and reducing unnecessary access are future security improvements.

## Router Port Forwarding

I use router port forwarding to allow friends to connect to hosted multiplayer game servers.

Minecraft and Palworld have forwarding rules configured, although neither game server application is currently running.

The router also contains a forwarding rule for a previously used game server.

Specific port forwarding details are intentionally excluded from this public repository.

## UPnP Configuration

Universal Plug and Play (UPnP) is enabled on my router.

At the time of inspection, the UPnP port mapping table contained no entries.

UPnP can allow compatible applications to request automatic port forwarding.

Reviewing whether UPnP is necessary is one of my planned security improvements.

## Network Service Monitoring

I use Linux commands to inspect network interfaces, routing, listening ports, and firewall rules.

### Check Network Interfaces

```bash
ip -br addr
```

Displays network interfaces and their assigned addresses.

### Check Routing

```bash
ip route
```

Displays routing information, including the default gateway.

### Check Listening Ports

```bash
sudo ss -tuln
```

Displays listening TCP ports and UDP sockets.

### Check Firewall Status

```bash
sudo ufw status verbose
```

Displays UFW status, default policies, and configured rules.

### Inspect Firewall Rules

```bash
sudo iptables -S
```

Displays iptables filter rules, including rules managed by Docker and Tailscale.

### Check Tailscale Status

```bash
tailscale status
```

Displays devices associated with the Tailscale network and their connection status.

## Security Considerations

My home lab uses several technologies that affect network security.

### Current Security Measures

- UFW is enabled with a default-deny incoming policy.
- Tailscale provides encrypted remote connectivity.
- Router port forwarding is configured for selected game services.
- Docker networks provide container networking and traffic separation.
- Firewall logging is enabled.

### Areas for Improvement

- Review unnecessary firewall exceptions.
- Restrict management services to trusted networks where practical.
- Review Docker-published ports and their interaction with UFW.
- Evaluate whether UPnP needs to remain enabled.
- Review existing router port forwarding rules.
- Verify access restrictions for administrative interfaces.
- Continue learning Linux firewall and network security fundamentals.

The current configuration provides a foundation for learning, but additional security review and testing are needed before considering the environment fully hardened.

## What I Learned

Working with my home lab has helped me better understand:

- Private IPv4 networking and default gateways.
- Ethernet and virtual network interfaces.
- Docker bridge networking.
- TCP and UDP listening ports.
- Firewall rules and default policies.
- Router port forwarding.
- Remote access through Tailscale.
- The importance of limiting unnecessary network exposure.

## Future Improvements

I plan to continue improving my home lab by reviewing firewall rules, reducing unnecessary open ports, testing remote access restrictions, and documenting changes.

My goal is to develop practical skills relevant to Linux system administration, network administration, and cybersecurity.
