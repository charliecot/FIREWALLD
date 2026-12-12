# LINUX FIREWALL ADMINISTRATION
## Ubuntu and Red Hat-Based Linux Distributions

**Distributions covered:**
- Ubuntu and Debian-based distributions.
- Red Hat Enterprise Linux (RHEL).
- Rocky Linux.
- AlmaLinux.
- Fedora.

---

# TABLE OF CONTENTS

1. Introduction to Firewalls
2. Understanding Linux Firewall Architecture
3. Firewall Tools in Linux
4. Ubuntu Firewall Administration (UFW)
5. Understanding UFW Rules and Options
6. UFW Application Profiles
7. UFW Logging and Configuration
8. Red Hat Firewall Administration (firewalld)
9. Understanding firewall-cmd
10. Firewall Zones
11. Runtime and Permanent Configurations
12. Managing Firewall Services
13. Managing Firewall Ports
14. Managing Source IP Addresses
15. Managing Network Interfaces
16. Rich Rules
17. Masquerading and NAT
18. Port Forwarding
19. ICMP Configuration
20. Firewall Logging
21. Panic Mode
22. Firewall Policies
23. Custom Firewall Services
24. Firewall Configuration Files
25. nftables
26. iptables
27. Firewall Troubleshooting
28. Ubuntu vs Red Hat Comparison
29. Practical Server Configuration
30. Important Commands and Manuals

---

# 1. INTRODUCTION TO FIREWALLS

A firewall is a security mechanism that controls network traffic entering, leaving or passing through a computer.

It determines which network connections should be allowed, rejected or dropped.

For example, imagine a Linux server running:

- SSH on port 22.
- HTTP on port 80.
- HTTPS on port 443.
- MySQL on port 3306.
- PostgreSQL on port 5432.

You may want users to access your website but prevent external users from accessing your database directly.

A firewall allows you to implement these restrictions.

## 1.1 Types of firewall actions

| Action | Meaning |
|---|---|
| ACCEPT | Allow the network traffic |
| REJECT | Deny traffic and send a rejection response |
| DROP | Discard traffic without sending a response |

## 1.2 Network traffic directions

| Direction | Meaning |
|---|---|
| INPUT | Traffic coming into the local machine |
| OUTPUT | Traffic leaving the local machine |
| FORWARD | Traffic passing through the machine to another destination |

Example:

- A user connecting to your SSH server generates incoming traffic.
- Your server downloading updates generates outgoing traffic.
- Your Linux computer acting as a router handles forwarded traffic.

---

# 2. UNDERSTANDING LINUX FIREWALL ARCHITECTURE

Linux firewall administration involves different layers.

| Component | Function |
|---|---|
| Netfilter | Kernel framework for packet filtering, NAT and related networking operations |
| nftables | Modern packet-filtering rules interface |
| iptables | Older firewall rules interface |
| firewalld | Dynamic firewall management service |
| firewall-cmd | Command-line tool for firewalld |
| UFW | Simplified firewall management tool |
| OpenSSL | Cryptographic library, not a firewall |
| systemd | Manages firewall services |

Important distinction:

UFW and firewalld are management tools. They configure firewall rules that are enforced through the Linux networking subsystem.

Do not confuse the firewall management tool with the underlying firewall framework.

---

# 3. FIREWALL TOOLS IN LINUX

Different Linux distributions commonly use different firewall management tools.

| Distribution | Common firewall management |
|---|---|
| Ubuntu | UFW |
| Debian | nftables or UFW |
| RHEL | firewalld |
| Rocky Linux | firewalld |
| AlmaLinux | firewalld |
| Fedora | firewalld |

Ubuntu can also use firewalld, and Red Hat-based distributions can use nftables directly.

However, learn the distribution's standard management tool first.

## 3.1 Identify your Linux distribution

```bash
cat /etc/os-release
```

## 3.2 Check installed firewall tools

```bash
command -v ufw
command -v firewall-cmd
command -v nft
command -v iptables
```

---

# PART A: UBUNTU FIREWALL ADMINISTRATION

# 4. WHAT IS UFW?

UFW means Uncomplicated Firewall.

It is a simplified firewall administration tool commonly used on Ubuntu.

Instead of manually writing complicated firewall rules, UFW allows administrators to use simple commands.

Examples:

```bash
sudo ufw allow 22/tcp
sudo ufw deny 3306/tcp
sudo ufw status
```

## 4.1 Install UFW

```bash
sudo apt update
sudo apt install ufw
```

Check its version:

```bash
ufw version
```

Check its status:

```bash
sudo ufw status
```

## 4.2 Enable and disable UFW

Enable:

```bash
sudo ufw enable
```

Disable:

```bash
sudo ufw disable
```

Check status:

```bash
sudo ufw status
```

Detailed status:

```bash
sudo ufw status verbose
```

Display numbered rules:

```bash
sudo ufw status numbered
```

Important: Before enabling UFW on a remote server, allow SSH first to avoid locking yourself out.

---

# 5. UNDERSTANDING UFW RULES AND OPTIONS

## 5.1 Allow traffic

Allow SSH:

```bash
sudo ufw allow 22/tcp
```

Allow HTTP:

```bash
sudo ufw allow 80/tcp
```

Allow HTTPS:

```bash
sudo ufw allow 443/tcp
```

Allow DNS:

```bash
sudo ufw allow 53
```

Allow a specific port:

```bash
sudo ufw allow 8080/tcp
```

Allow a port range:

```bash
sudo ufw allow 5000:5010/tcp
```

## 5.2 Deny traffic

Deny MySQL:

```bash
sudo ufw deny 3306/tcp
```

Deny PostgreSQL:

```bash
sudo ufw deny 5432/tcp
```

Deny a particular port:

```bash
sudo ufw deny 8080/tcp
```

## 5.3 Reject traffic

```bash
sudo ufw reject 3306/tcp
```

Difference:

- `allow`: permits traffic.
- `deny`: blocks traffic silently.
- `reject`: blocks traffic and sends a rejection response.

## 5.4 Delete a rule

Delete an allow rule:

```bash
sudo ufw delete allow 80/tcp
```

Delete a deny rule:

```bash
sudo ufw delete deny 3306/tcp
```

Delete by rule number:

```bash
sudo ufw status numbered
sudo ufw delete 2
```

## 5.5 Allow or deny by application name

```bash
sudo ufw allow OpenSSH
```

```bash
sudo ufw allow 'Nginx Full'
```

Application profiles are discussed later.

## 5.6 Specify a network interface

Allow SSH through a particular interface:

```bash
sudo ufw allow in on eth0 to any port 22 proto tcp
```

Allow outgoing traffic through an interface:

```bash
sudo ufw allow out on eth0 to any port 443 proto tcp
```

Replace `eth0` with the actual interface name.

Find interfaces:

```bash
ip link show
```

## 5.7 Allow traffic from a specific IP

```bash
sudo ufw allow from 192.168.1.50
```

Allow that IP to access SSH:

```bash
sudo ufw allow from 192.168.1.50 to any port 22 proto tcp
```

Deny an IP:

```bash
sudo ufw deny from 192.168.1.100
```

Allow an entire subnet:

```bash
sudo ufw allow from 192.168.1.0/24
```

---

# 6. UNDERSTANDING UFW DEFAULT POLICIES

Default policies determine what happens to traffic when no specific rule matches.

Check the current configuration:

```bash
sudo ufw status verbose
```

Set default incoming policy:

```bash
sudo ufw default deny incoming
```

Set default outgoing policy:

```bash
sudo ufw default allow outgoing
```

Set default forwarded policy:

```bash
sudo ufw default deny routed
```

Common server configuration:

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw default deny routed
```

Explanation:

| Policy | Purpose |
|---|---|
| deny incoming | Block unsolicited incoming traffic |
| allow outgoing | Permit outgoing connections |
| deny routed | Block forwarded traffic by default |

These defaults do not override explicit rules that allow traffic.

---

# 7. UFW APPLICATION PROFILES

An application profile contains predefined firewall rules for an application.

For example, an SSH profile may define the port required by the SSH server.

List available profiles:

```bash
sudo ufw app list
```

Display information about a profile:

```bash
sudo ufw app info OpenSSH
```

Allow OpenSSH:

```bash
sudo ufw allow OpenSSH
```

Allow Nginx:

```bash
sudo ufw allow 'Nginx Full'
```

Application profiles are commonly stored in:

```text
/etc/ufw/applications.d/
```

You can inspect the directory:

```bash
ls /etc/ufw/applications.d/
```

Create a custom profile:

```bash
sudo nano /etc/ufw/applications.d/myapp
```

Example content:

```ini
[MyApplication]
title=My Custom Application
description=Custom application running on TCP port 9000
ports=9000/tcp
```

Reload UFW:

```bash
sudo ufw app update MyApplication
```

Allow the application:

```bash
sudo ufw allow MyApplication
```

---

# 8. UFW LOGGING

Logging helps administrators investigate firewall activity.

Enable logging:

```bash
sudo ufw logging on
```

Disable logging:

```bash
sudo ufw logging off
```

Set logging level:

```bash
sudo ufw logging low
```

Other levels:

| Level | Meaning |
|---|---|
| off | Disable logging |
| low | Log blocked packets |
| medium | More detailed logging |
| high | High-volume logging |
| full | Very detailed logging |

View UFW-related logs:

```bash
sudo journalctl -k | grep -i ufw
```

On Ubuntu, logs may also be stored in:

```text
/var/log/ufw.log
```

View:

```bash
sudo tail -f /var/log/ufw.log
```

---

# 9. UFW CONFIGURATION FILES

Important configuration locations:

| Path | Purpose |
|---|---|
| `/etc/default/ufw` | Main UFW defaults and general settings |
| `/etc/ufw/ufw.conf` | UFW enablement and logging configuration |
| `/etc/ufw/before.rules` | Rules applied before ordinary IPv4 filtering rules |
| `/etc/ufw/after.rules` | Rules applied after ordinary IPv4 filtering rules |
| `/etc/ufw/before6.rules` | IPv6 rules applied before ordinary filtering |
| `/etc/ufw/after6.rules` | IPv6 rules applied after ordinary filtering |
| `/etc/ufw/user.rules` | Generated user IPv4 rules |
| `/etc/ufw/user6.rules` | Generated user IPv6 rules |
| `/etc/ufw/applications.d/` | Application profiles |

Inspect UFW defaults:

```bash
sudo nano /etc/default/ufw
```

Inspect UFW configuration:

```bash
sudo nano /etc/ufw/ufw.conf
```

Important: Prefer `ufw` commands for managing ordinary firewall rules. Do not manually edit generated user rule files unless you understand the UFW rule-processing system.

---

# 10. RESETTING UFW

Reset removes user-defined UFW rules and returns the firewall to its initial disabled state.

```bash
sudo ufw reset
```

Enable again after configuring your rules:

```bash
sudo ufw enable
```

Warning: Resetting removes existing rules, so back up important configurations first.

---

# PART B: RED HAT FIREWALL ADMINISTRATION

# 11. WHAT IS FIREWALLD?

Firewalld is a dynamic firewall management service commonly used on:

- RHEL.
- Rocky Linux.
- AlmaLinux.
- Fedora.

It manages firewall rules through zones, services, ports, policies and rich rules.

It commonly uses nftables as its firewall backend.

## 11.1 Install firewalld

On RHEL-based distributions:

```bash
sudo dnf install firewalld
```

On older systems:

```bash
sudo yum install firewalld
```

Check the version:

```bash
firewall-cmd --version
```

Check the service:

```bash
systemctl status firewalld
```

## 11.2 Start and enable firewalld

```bash
sudo systemctl start firewalld
```

Enable automatic startup:

```bash
sudo systemctl enable firewalld
```

Start and enable together:

```bash
sudo systemctl enable --now firewalld
```

Other service commands:

```bash
sudo systemctl stop firewalld
sudo systemctl restart firewalld
sudo systemctl reload firewalld
sudo systemctl disable firewalld
```

---

# 12. UNDERSTANDING FIREWALL-CMD

`firewall-cmd` is the command-line administration tool for firewalld.

Examples:

```bash
sudo firewall-cmd --state
sudo firewall-cmd --get-zones
sudo firewall-cmd --list-all
```

Relationship:

| Component | Purpose |
|---|---|
| firewalld | Firewall management service |
| firewall-cmd | Command-line administration |
| nftables | Packet-filtering backend |
| Zones | Network trust configurations |
| Services | Predefined port and protocol definitions |

## 12.1 Common firewall-cmd options

| Option | Purpose |
|---|---|
| `--help` | Display help |
| `--version` | Display version |
| `--state` | Check whether firewalld is running |
| `--reload` | Reload permanent configurations |
| `--complete-reload` | Perform a complete reload |
| `--check-config` | Validate configuration |
| `--permanent` | Modify permanent configuration |
| `--runtime-to-permanent` | Save runtime configuration as permanent |
| `--list-all` | Display all settings in a zone |
| `--list-all-zones` | Display all zones and settings |
| `--get-default-zone` | Display default zone |
| `--set-default-zone` | Change default zone |
| `--get-active-zones` | Display active zones |
| `--get-zones` | Display available zones |
| `--get-services` | Display available services |
| `--timeout` | Set expiration time for supported runtime rules |
| `--quiet` | Suppress normal command output |

---

# 13. FIREWALL ZONES

A zone represents a level of trust assigned to a network connection.

Common firewalld zones:

| Zone | Purpose |
|---|---|
| drop | Drop incoming packets without responding |
| block | Reject incoming packets |
| public | Untrusted public networks |
| external | External networks, often involving NAT |
| dmz | Public-facing servers with restricted access |
| work | Work networks |
| home | Home networks |
| internal | Trusted internal networks |
| trusted | Accept all network traffic |

## 13.1 List zones

```bash
firewall-cmd --get-zones
```

## 13.2 Display default zone

```bash
firewall-cmd --get-default-zone
```

## 13.3 Display active zones

```bash
firewall-cmd --get-active-zones
```

## 13.4 Change default zone

```bash
sudo firewall-cmd --set-default-zone=public
```

## 13.5 Display zone configuration

```bash
firewall-cmd --zone=public --list-all
```

Display all zones:

```bash
firewall-cmd --list-all-zones
```

## 13.6 Assign network interface to a zone

Temporary:

```bash
sudo firewall-cmd --zone=public --add-interface=eth0
```

Permanent:

```bash
sudo firewall-cmd --permanent --zone=public --add-interface=eth0
sudo firewall-cmd --reload
```

Remove an interface:

```bash
sudo firewall-cmd --permanent --zone=public --remove-interface=eth0
sudo firewall-cmd --reload
```

Display the zone assigned to an interface:

```bash
firewall-cmd --get-zone-of-interface=eth0
```

Find interface names:

```bash
ip link show
```

---

# 14. RUNTIME AND PERMANENT CONFIGURATIONS

Firewalld maintains two configurations.

## 14.1 Runtime configuration

Contains firewall rules currently active in the running service.

Example:

```bash
sudo firewall-cmd --add-port=8080/tcp
```

This changes the runtime configuration.

The change may disappear after reload or restart.

## 14.2 Permanent configuration

Stores rules so they survive reloads and service restarts.

Example:

```bash
sudo firewall-cmd --permanent --add-port=8080/tcp
```

Apply permanent rules:

```bash
sudo firewall-cmd --reload
```

## 14.3 Runtime vs permanent

| Command | Purpose |
|---|---|
| `--add-port` | Add a runtime port rule |
| `--permanent --add-port` | Save a permanent port rule |
| `--reload` | Apply permanent configuration |
| `--runtime-to-permanent` | Save current runtime configuration |

Example:

```bash
sudo firewall-cmd --permanent --add-port=8080/tcp
sudo firewall-cmd --reload
```

---

# 15. MANAGING FIREWALL SERVICES

A service is a predefined collection of firewall rules.

Common services:

| Service | Port | Protocol |
|---|---|---|
| ssh | 22 | TCP |
| http | 80 | TCP |
| https | 443 | TCP |
| dns | 53 | TCP/UDP |
| smtp | 25 | TCP |
| mysql | 3306 | TCP |
| postgresql | 5432 | TCP |
| ftp | 21 | TCP |

## 15.1 List available services

```bash
firewall-cmd --get-services
```

## 15.2 Display service information

```bash
firewall-cmd --info-service=http
```

## 15.3 Allow HTTP

```bash
sudo firewall-cmd --add-service=http
```

## 15.4 Allow HTTPS

```bash
sudo firewall-cmd --add-service=https
```

## 15.5 Allow SSH permanently

```bash
sudo firewall-cmd --permanent --add-service=ssh
sudo firewall-cmd --reload
```

## 15.6 Remove a service

```bash
sudo firewall-cmd --remove-service=http
```

Permanent removal:

```bash
sudo firewall-cmd --permanent --remove-service=http
sudo firewall-cmd --reload
```

## 15.7 Check whether a service is allowed

```bash
firewall-cmd --query-service=http
```

Permanent configuration:

```bash
firewall-cmd --permanent --query-service=http
```

## 15.8 List allowed services

```bash
firewall-cmd --list-services
```

---

# 16. MANAGING FIREWALL PORTS

A port is a communication endpoint used by an application.

## 16.1 Open a TCP port

```bash
sudo firewall-cmd --add-port=8080/tcp
```

## 16.2 Open a UDP port

```bash
sudo firewall-cmd --add-port=5000/udp
```

## 16.3 Open a port permanently

```bash
sudo firewall-cmd --permanent --add-port=8080/tcp
sudo firewall-cmd --reload
```

## 16.4 Open a range of ports

```bash
sudo firewall-cmd --permanent --add-port=5000-5010/tcp
sudo firewall-cmd --reload
```

## 16.5 Remove a port

```bash
sudo firewall-cmd --remove-port=8080/tcp
```

## 16.6 Check whether a port is allowed

```bash
firewall-cmd --query-port=8080/tcp
```

## 16.7 Display allowed ports

```bash
firewall-cmd --list-ports
```

## 16.8 Service vs port

Allow a service:

```bash
sudo firewall-cmd --add-service=http
```

Allow a port:

```bash
sudo firewall-cmd --add-port=80/tcp
```

The service method uses a predefined service definition, while the port method directly specifies a protocol and port.

---

# 17. MANAGING SOURCE IP ADDRESSES

A source IP identifies where network traffic originates.

Add a source IP to a zone:

```bash
sudo firewall-cmd --zone=trusted --add-source=192.168.1.50
```

Permanent:

```bash
sudo firewall-cmd --permanent --zone=trusted --add-source=192.168.1.50
sudo firewall-cmd --reload
```

Add an entire subnet:

```bash
sudo firewall-cmd --permanent --zone=trusted --add-source=192.168.1.0/24
sudo firewall-cmd --reload
```

Remove a source:

```bash
sudo firewall-cmd --zone=trusted --remove-source=192.168.1.50
```

List configured sources:

```bash
firewall-cmd --zone=trusted --list-sources
```

Warning: The trusted zone permits all traffic. For production systems, use a less permissive zone with specific rules where possible.

---

# 18. RICH RULES

Rich rules provide advanced firewall configuration.

They support:

- Source IP addresses.
- Destination IP addresses.
- Protocols.
- Ports.
- Services.
- Logging.
- Rate limiting.
- Accept, reject and drop actions.

## 18.1 Allow SSH from a specific IP

```bash
sudo firewall-cmd --permanent --zone=public \
--add-rich-rule='rule family="ipv4" source address="192.168.1.50" service name="ssh" accept'

sudo firewall-cmd --reload
```

## 18.2 Drop traffic from an IP

```bash
sudo firewall-cmd --permanent --zone=public \
--add-rich-rule='rule family="ipv4" source address="192.168.1.100" drop'

sudo firewall-cmd --reload
```

## 18.3 Reject traffic from an IP

```bash
sudo firewall-cmd --permanent --zone=public \
--add-rich-rule='rule family="ipv4" source address="192.168.1.100" reject'

sudo firewall-cmd --reload
```

## 18.4 Allow HTTP from a specific network

```bash
sudo firewall-cmd --permanent --zone=public \
--add-rich-rule='rule family="ipv4" source address="192.168.1.0/24" service name="http" accept'

sudo firewall-cmd --reload
```

## 18.5 Log matching SSH traffic

```bash
sudo firewall-cmd --permanent --zone=public \
--add-rich-rule='rule family="ipv4" service name="ssh" log prefix="SSH-ACCESS: " accept'

sudo firewall-cmd --reload
```

List rich rules:

```bash
firewall-cmd --list-rich-rules
```

Remove a rich rule using its exact definition:

```bash
sudo firewall-cmd --permanent --zone=public \
--remove-rich-rule='rule family="ipv4" source address="192.168.1.100" drop'

sudo firewall-cmd --reload
```

---

# 19. MASQUERADING AND NAT

NAT means Network Address Translation.

Masquerading allows computers on a private network to communicate with external networks using the router's outgoing address.

Example:

- Router: 192.168.1.1
- Private computer: 192.168.1.20
- External network: Internet

Enable masquerading:

```bash
sudo firewall-cmd --zone=external --add-masquerade
```

Permanent:

```bash
sudo firewall-cmd --permanent --zone=external --add-masquerade
sudo firewall-cmd --reload
```

Check:

```bash
firewall-cmd --zone=external --query-masquerade
```

Disable:

```bash
sudo firewall-cmd --zone=external --remove-masquerade
```

Masquerading alone does not configure a complete router. IP forwarding and appropriate routing rules are also required.

---

# 20. PORT FORWARDING

Port forwarding redirects incoming traffic to another port or destination machine.

Example: Redirect port 8080 to port 80 on another server.

```bash
sudo firewall-cmd --permanent --zone=public \
--add-forward-port=port=8080:proto=tcp:toport=80:toaddr=192.168.1.20

sudo firewall-cmd --reload
```

List forwarding rules:

```bash
firewall-cmd --list-forward-ports
```

Remove a forwarding rule:

```bash
sudo firewall-cmd --permanent --zone=public \
--remove-forward-port=port=8080:proto=tcp:toport=80:toaddr=192.168.1.20

sudo firewall-cmd --reload
```

Forwarding generally requires IP forwarding and suitable routing.

---

# 21. ICMP CONFIGURATION

ICMP means Internet Control Message Protocol.

It is used for network diagnostics and error reporting.

The ping command uses ICMP Echo Request and Echo Reply messages.

List available ICMP types:

```bash
firewall-cmd --get-icmptypes
```

List blocked ICMP types:

```bash
firewall-cmd --list-icmp-blocks
```

Block ping requests:

```bash
sudo firewall-cmd --permanent --zone=public \
--add-icmp-block=echo-request

sudo firewall-cmd --reload
```

Remove the block:

```bash
sudo firewall-cmd --permanent --zone=public \
--remove-icmp-block=echo-request

sudo firewall-cmd --reload
```

Check ICMP inversion:

```bash
firewall-cmd --query-icmp-block-inversion
```

ICMP inversion changes the interpretation of the configured ICMP blocks.

---

# 22. FIREWALL LOGGING

Logging allows administrators to investigate network traffic rejected or dropped by the firewall.

Check denied-traffic logging:

```bash
firewall-cmd --get-log-denied
```

Enable logging:

```bash
sudo firewall-cmd --set-log-denied=all
```

Available options:

| Option | Purpose |
|---|---|
| off | Disable denied-traffic logging |
| all | Log all denied traffic |
| unicast | Log denied unicast traffic |
| broadcast | Log denied broadcast traffic |
| multicast | Log denied multicast traffic |

View kernel messages:

```bash
sudo journalctl -k
```

Search for denied traffic:

```bash
sudo journalctl -k | grep -iE 'DROP|REJECT'
```

View firewalld service logs:

```bash
sudo journalctl -u firewalld
```

Follow logs continuously:

```bash
sudo journalctl -u firewalld -f
```

---

# 23. PANIC MODE

Panic mode immediately blocks network traffic.

Enable:

```bash
sudo firewall-cmd --panic-on
```

Check:

```bash
firewall-cmd --query-panic
```

Disable:

```bash
sudo firewall-cmd --panic-off
```

Warning: Panic mode may disconnect remote SSH sessions. Use it carefully.

---

# 24. FIREWALL POLICIES

Firewalld policies provide additional control over traffic flowing between zones and between zones and the host.

List policies:

```bash
firewall-cmd --get-policies
```

Display policy configurations:

```bash
firewall-cmd --list-all-policies
```

Display a particular policy:

```bash
firewall-cmd --info-policy=policyname
```

Create a policy:

```bash
sudo firewall-cmd --permanent --new-policy=internalToExternal
```

Policies can define ingress zones, egress zones and rules controlling communication between them.

Manual:

```bash
man firewalld.policies
```

---

# 25. CREATING CUSTOM FIREWALL SERVICES

Suppose your application uses TCP port 9000.

Create a custom service:

```bash
sudo firewall-cmd --permanent --new-service=myapp
```

Add a description:

```bash
sudo firewall-cmd --permanent --service=myapp \
--set-description="My custom application"
```

Add the port:

```bash
sudo firewall-cmd --permanent --service=myapp \
--add-port=9000/tcp
```

Allow the service in the public zone:

```bash
sudo firewall-cmd --permanent --zone=public \
--add-service=myapp
```

Apply:

```bash
sudo firewall-cmd --reload
```

Display the service:

```bash
firewall-cmd --info-service=myapp
```

Custom service definitions are stored in:

```text
/etc/firewalld/services/
```

Example:

```text
/etc/firewalld/services/myapp.xml
```

---

# 26. FIREWALLD CONFIGURATION FILES

Important locations:

| Path | Purpose |
|---|---|
| `/etc/firewalld/firewalld.conf` | Main firewalld configuration |
| `/etc/firewalld/zones/` | Custom and modified zone definitions |
| `/etc/firewalld/services/` | Custom service definitions |
| `/etc/firewalld/policies/` | Custom policy definitions |
| `/usr/lib/firewalld/zones/` | Default zone definitions |
| `/usr/lib/firewalld/services/` | Default service definitions |
| `/usr/lib/firewalld/icmptypes/` | ICMP type definitions |

Inspect the main configuration:

```bash
sudo nano /etc/firewalld/firewalld.conf
```

Important properties:

| Property | Purpose |
|---|---|
| DefaultZone | Default firewall zone |
| FirewallBackend | Firewall backend selection |
| LogDenied | Denied traffic logging |
| CleanupOnExit | Cleanup when firewalld exits |
| FlushAllOnReload | Controls flushing of direct rules during reload |
| IPv6_rpfilter | IPv6 reverse-path filtering |
| IndividualCalls | Controls how firewall rules are applied |

Manual:

```bash
man firewalld.conf
```

Important: Do not directly modify package-provided files under `/usr/lib/firewalld/`. Put custom configurations under `/etc/firewalld/`.

---

# PART C: NFTABLES AND IPTABLES

# 27. WHAT IS NFTABLES?

nftables is the modern Linux packet-filtering framework.

It replaces many traditional iptables use cases and provides a unified interface for IPv4 and IPv6 firewall rules.

Check its version:

```bash
nft --version
```

Display all active rules:

```bash
sudo nft list ruleset
```

Check the nftables service:

```bash
systemctl status nftables
```

Main configuration file:

```text
/etc/nftables.conf
```

Inspect:

```bash
sudo nano /etc/nftables.conf
```

## 27.1 Basic nftables commands

List tables:

```bash
sudo nft list tables
```

List chains:

```bash
sudo nft list chains
```

List a particular table:

```bash
sudo nft list table inet filter
```

Check syntax without applying:

```bash
sudo nft -c -f /etc/nftables.conf
```

Apply a configuration file:

```bash
sudo nft -f /etc/nftables.conf
```

Flush all nftables rules:

```bash
sudo nft flush ruleset
```

Warning: Flushing the ruleset can remove firewall protection and interfere with firewalld or UFW. Never use it casually on a production server.

## 27.2 Basic nftables example

The following is an illustrative standalone configuration. Do not load it alongside another manager without planning how their rules interact.

```nft
table inet filter {
    chain input {
        type filter hook input priority filter;
        policy drop;

        iifname "lo" accept
        ct state established,related accept
        tcp dport 22 accept
        tcp dport 80 accept
        tcp dport 443 accept
    }

    chain forward {
        type filter hook forward priority filter;
        policy drop;
    }

    chain output {
        type filter hook output priority filter;
        policy accept;
    }
}
```

Explanation:

- `table inet filter`: Creates a table for IPv4 and IPv6.
- `chain input`: Handles incoming traffic.
- `chain forward`: Handles forwarded traffic.
- `chain output`: Handles outgoing traffic.
- `policy drop`: Drops traffic that does not match an allow rule.
- `iifname "lo" accept`: Allows loopback traffic.
- `ct state established,related accept`: Allows established and related connections.
- `tcp dport 22 accept`: Allows SSH.
- `tcp dport 80 accept`: Allows HTTP.
- `tcp dport 443 accept`: Allows HTTPS.

Save this as `/etc/nftables.conf` only when you intend to manage the firewall directly with nftables.

---

# 28. WHAT IS IPTABLES?

iptables is a traditional Linux firewall administration interface.

It is used to configure packet filtering and NAT.

Check the version:

```bash
iptables --version
```

Display IPv4 rules:

```bash
sudo iptables -L -n -v
```

Display IPv6 rules:

```bash
sudo ip6tables -L -n -v
```

Display NAT rules:

```bash
sudo iptables -t nat -L -n -v
```

Important chains:

| Chain | Purpose |
|---|---|
| INPUT | Incoming traffic to the local machine |
| OUTPUT | Outgoing traffic from the local machine |
| FORWARD | Traffic passing through the machine |
| PREROUTING | Processes packets before routing decisions |
| POSTROUTING | Processes packets after routing decisions |

Modern systems may use an iptables compatibility interface backed by nftables.

Do not assume iptables commands and nftables commands maintain independent firewall configurations.

---

# PART D: TROUBLESHOOTING

# 29. FIREWALL TROUBLESHOOTING

## 29.1 Check network interfaces

```bash
ip link show
```

## 29.2 Check IP addresses

```bash
ip addr show
```

## 29.3 Check routing table

```bash
ip route
```

## 29.4 Check listening ports

```bash
sudo ss -tulnp
```

## 29.5 Check established connections

```bash
sudo ss -tunap
```

## 29.6 Test a remote port

```bash
nc -vz 192.168.1.20 8080
```

## 29.7 Check UFW

```bash
sudo ufw status verbose
sudo journalctl -k | grep -i ufw
```

## 29.8 Check firewalld

```bash
sudo firewall-cmd --state
sudo firewall-cmd --list-all
sudo journalctl -u firewalld
```

## 29.9 Check nftables

```bash
sudo nft list ruleset
```

## 29.10 Check system logs

```bash
sudo journalctl -xe
```

Important troubleshooting principle:

A port can be blocked because:

1. The application is not running.
2. The application is listening on the wrong IP address.
3. The firewall is blocking the port.
4. The routing configuration is incorrect.
5. Another network firewall is blocking traffic.
6. The service is bound only to localhost.

A firewall allowing a port does not mean an application is listening on it.

---

# PART E: COMPARISON AND PRACTICAL CONFIGURATION

# 30. UBUNTU VS RED HAT FIREWALL COMPARISON

| Task | Ubuntu (UFW) | Red Hat (firewalld) |
|---|---|---|
| Install | `apt install ufw` | `dnf install firewalld` |
| Enable | `ufw enable` | `systemctl enable --now firewalld` |
| Disable | `ufw disable` | `systemctl stop firewalld` |
| Check status | `ufw status` | `firewall-cmd --state` |
| Allow SSH | `ufw allow 22/tcp` | `firewall-cmd --add-service=ssh` |
| Allow HTTP | `ufw allow 80/tcp` | `firewall-cmd --add-service=http` |
| Allow HTTPS | `ufw allow 443/tcp` | `firewall-cmd --add-service=https` |
| Open port | `ufw allow 8080/tcp` | `firewall-cmd --add-port=8080/tcp` |
| Deny port | `ufw deny 3306/tcp` | No direct equivalent; use a suitable zone or rule |
| Remove rule | `ufw delete allow 80/tcp` | `firewall-cmd --remove-service=http` |
| List rules | `ufw status numbered` | `firewall-cmd --list-all` |
| Persistent rules | UFW rules are persistent | Use `--permanent` |
| Logging | `ufw logging on` | `firewall-cmd --set-log-denied=all` |
| Main config | `/etc/default/ufw` | `/etc/firewalld/firewalld.conf` |

Remember that UFW and firewalld have different rule models. Their commands are not always direct equivalents.

---

# 31. PRACTICAL EXERCISE: CONFIGURE A WEB SERVER

Suppose you are administering a Linux web server.

Requirements:

1. Allow SSH.
2. Allow HTTP.
3. Allow HTTPS.
4. Allow application port 8080.
5. Prevent public access to MySQL.
6. Ensure the firewall rules persist.

## 31.1 UBUNTU SOLUTION

Install UFW:

```bash
sudo apt update
sudo apt install ufw
```

Set default policies:

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

Allow SSH:

```bash
sudo ufw allow 22/tcp
```

Allow HTTP:

```bash
sudo ufw allow 80/tcp
```

Allow HTTPS:

```bash
sudo ufw allow 443/tcp
```

Allow application port:

```bash
sudo ufw allow 8080/tcp
```

Enable UFW:

```bash
sudo ufw enable
```

Verify:

```bash
sudo ufw status verbose
```

If MySQL is already exposed through an allow rule, remove that rule or explicitly deny the port:

```bash
sudo ufw deny 3306/tcp
```

Also configure MySQL to listen only on the intended address and restrict database access.

## 31.2 RED HAT SOLUTION

Install firewalld:

```bash
sudo dnf install firewalld
```

Start and enable:

```bash
sudo systemctl enable --now firewalld
```

Allow SSH:

```bash
sudo firewall-cmd --permanent --zone=public --add-service=ssh
```

Allow HTTP:

```bash
sudo firewall-cmd --permanent --zone=public --add-service=http
```

Allow HTTPS:

```bash
sudo firewall-cmd --permanent --zone=public --add-service=https
```

Allow application port:

```bash
sudo firewall-cmd --permanent --zone=public --add-port=8080/tcp
```

Apply:

```bash
sudo firewall-cmd --reload
```

Verify:

```bash
sudo firewall-cmd --zone=public --list-all
```

If MySQL is not explicitly allowed, do not add it. Check all zones, policies and other firewall rules before concluding that it is inaccessible.

---

# 32. IMPORTANT FIREWALL COMMANDS TO MEMORIZE

## Ubuntu

```bash
sudo ufw status
sudo ufw status verbose
sudo ufw enable
sudo ufw disable
sudo ufw allow 22/tcp
sudo ufw deny 3306/tcp
sudo ufw reject 5432/tcp
sudo ufw delete allow 80/tcp
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw logging on
sudo ufw reset
sudo ufw app list
sudo ufw app info OpenSSH
```

## Red Hat

```bash
sudo systemctl enable --now firewalld
sudo firewall-cmd --state
sudo firewall-cmd --get-default-zone
sudo firewall-cmd --get-zones
sudo firewall-cmd --get-active-zones
sudo firewall-cmd --list-all
sudo firewall-cmd --list-all-zones
sudo firewall-cmd --add-service=http
sudo firewall-cmd --add-port=8080/tcp
sudo firewall-cmd --permanent --add-service=ssh
sudo firewall-cmd --permanent --add-port=8080/tcp
sudo firewall-cmd --reload
sudo firewall-cmd --query-port=8080/tcp
sudo firewall-cmd --list-services
sudo firewall-cmd --list-ports
sudo firewall-cmd --check-config
```

## General Linux networking

```bash
ip link show
ip addr show
ip route
ss -tulnp
ss -tunap
nft list ruleset
iptables -L -n -v
journalctl -xe
```

---

# 33. IMPORTANT MANUAL PAGES

Ubuntu:

```bash
man ufw
man ufw-framework
man ufw-applications
```

Red Hat:

```bash
man firewalld
man firewall-cmd
man firewalld.conf
man firewalld.zones
man firewalld.services
man firewalld.richlanguage
man firewalld.policies
```

General Linux firewall:

```bash
man nft
man iptables
man ip6tables
```

---

# 34. FINAL CONCEPTS TO UNDERSTAND

1. A firewall controls network traffic.
2. UFW is a simplified firewall management tool commonly used on Ubuntu.
3. Firewalld is a dynamic firewall management service commonly used on Red Hat-based distributions.
4. Firewall-cmd is the command-line tool for administering firewalld.
5. Zones define how network connections are treated.
6. Services represent predefined network access configurations.
7. Ports identify communication endpoints.
8. Rich rules provide advanced filtering.
9. Masquerading performs source NAT.
10. Port forwarding redirects traffic to another destination.
11. nftables is the modern Linux packet-filtering framework.
12. iptables is a traditional firewall administration interface.
13. Firewall rules do not automatically start applications.
14. A firewall should be configured according to the server's actual security requirements.

**Recommended learning order:**

1. Understand IP addresses, subnetting, TCP and UDP.
2. Understand ports and network services.
3. Learn UFW on Ubuntu.
4. Learn firewalld and firewall-cmd on Red Hat.
5. Understand zones, rich rules and policies.
6. Learn NAT and port forwarding.
7. Study nftables for advanced firewall administration.

**End of document.**
