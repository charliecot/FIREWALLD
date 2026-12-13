# Red Hat Linux – firewalld and firewall-cmd From Beginner to Advanced

## 1. What is a firewall?

A firewall is a security mechanism that controls network traffic entering or leaving a computer or network.

For example, imagine your Red Hat server is running:

- SSH on port 22.
- A web server on port 80.
- HTTPS on port 443.
- PostgreSQL on port 5432.

You may want users to access the web server but prevent unauthorized access to PostgreSQL.

The firewall helps you control this traffic.

## 2. What is firewalld?

`firewalld` is a firewall management service commonly used on Red Hat-based Linux distributions.

It manages firewall rules using zones, services, ports and other rules.

It works with the Linux packet-filtering infrastructure, commonly using the nftables backend.

The two important components are:

| Component | Purpose |
|---|---|
| `firewalld` | Background firewall service. |
| `firewall-cmd` | Command-line tool used to manage firewalld. |

Think of it this way:

- `firewalld` is the service doing the firewall management.
- `firewall-cmd` is the tool you use to communicate with that service.

## 3. Install firewalld

Check whether it is installed:

```bash
rpm -q firewalld
```

If it is not installed:

```bash
sudo dnf install firewalld -y
```

Check its status:

```bash
sudo systemctl status firewalld
```

Start it:

```bash
sudo systemctl start firewalld
```

Enable it to start automatically at boot:

```bash
sudo systemctl enable firewalld
```

Start and enable it together:

```bash
sudo systemctl enable --now firewalld
```

Stop it:

```bash
sudo systemctl stop firewalld
```

Restart it:

```bash
sudo systemctl restart firewalld
```

Check whether it is active:

```bash
sudo firewall-cmd --state
```

Expected output when running:

```text
running
```

**Important:** Do not disable your firewall on a remote server without understanding the effect. Make sure you have another way to access the machine.

---

# PART A: UNDERSTANDING FIREWALL ZONES

## 4. What is a zone?

A zone is a collection of firewall rules that defines how network traffic should be treated.

Instead of creating unrelated firewall rules for every network interface, you assign an interface or source address to a zone and configure the rules for that zone.

For example:

- A public network may use the `public` zone.
- A trusted internal network may use the `internal` zone.
- A highly trusted network may use the `trusted` zone.

## 5. Common firewalld zones

| Zone | Purpose |
|---|---|
| `drop` | Drops incoming unsolicited packets without responding. |
| `block` | Rejects incoming unsolicited traffic. |
| `public` | Used for public or untrusted networks. |
| `external` | Used for external networks, commonly with masquerading. |
| `dmz` | Used for systems in a demilitarized zone. |
| `work` | Used for work networks. |
| `home` | Used for home networks. |
| `internal` | Used for internal networks. |
| `trusted` | Trusts all network connections. |

**Important:** `trusted` is highly permissive. Do not use it on an untrusted network.

## 6. List available zones

```bash
firewall-cmd --get-zones
```

This displays the available zones.

Example output:

```text
block dmz drop external home internal public trusted work
```

## 7. Check the default zone

```bash
firewall-cmd --get-default-zone
```

The default zone is used for traffic that does not match another zone assignment.

Change the default zone:

```bash
sudo firewall-cmd --set-default-zone=public
```

Check again:

```bash
firewall-cmd --get-default-zone
```

## 8. Check active zones

```bash
firewall-cmd --get-active-zones
```

This shows zones currently associated with network interfaces or source addresses.

Example:

```text
public
  interfaces: ens160
```

Here, `ens160` is assigned to the public zone.

## 9. Display all rules in a zone

```bash
firewall-cmd --zone=public --list-all
```

Example:

```text
public
  target: default
  interfaces: ens160
  services: cockpit dhcpv6-client ssh
  ports:
  protocols:
  forward: yes
  masquerade: no
```

This gives you information about:

- The zone's target.
- Assigned interfaces.
- Allowed services.
- Allowed ports.
- Forwarding.
- Masquerading.

Display the rules of every zone:

```bash
firewall-cmd --list-all-zones
```

---

# PART B: UNDERSTANDING SERVICES AND PORTS

## 10. What is a port?

A port is a logical communication endpoint used by network applications.

For example:

| Port | Common service |
|---|---|
| 22 | SSH |
| 53 | DNS |
| 80 | HTTP |
| 443 | HTTPS |
| 3306 | MySQL |
| 5432 | PostgreSQL |
| 8080 | Alternative web server port |
| 27017 | MongoDB |

A firewall can allow or block traffic based on the port number and transport protocol.

The common transport protocols are:

- TCP
- UDP

For example:

```text
8080/tcp
```

means TCP traffic using port 8080.

```text
5353/udp
```

means UDP traffic using port 5353.

## 11. What is a firewall service?

A firewalld service is a predefined collection of firewall settings for an application or network service.

For example, the `http` service already knows which port is required for HTTP.

Instead of writing:

```bash
firewall-cmd --add-port=80/tcp
```

You can use:

```bash
firewall-cmd --add-service=http
```

Both can allow HTTP traffic, but the service name is easier to understand.

## 12. List available services

```bash
firewall-cmd --get-services
```

Check whether SSH is allowed:

```bash
firewall-cmd --query-service=ssh
```

Check HTTP:

```bash
firewall-cmd --query-service=http
```

The command returns `yes` or `no`.

List services allowed in the public zone:

```bash
firewall-cmd --zone=public --list-services
```

## 13. Allow a service

Allow SSH:

```bash
sudo firewall-cmd --add-service=ssh
```

Allow HTTP:

```bash
sudo firewall-cmd --add-service=http
```

Allow HTTPS:

```bash
sudo firewall-cmd --add-service=https
```

These commands change the runtime configuration by default.

## 14. Remove an allowed service

Remove HTTP:

```bash
sudo firewall-cmd --remove-service=http
```

Remove HTTPS:

```bash
sudo firewall-cmd --remove-service=https
```

Remove SSH:

```bash
sudo firewall-cmd --remove-service=ssh
```

Be careful when removing SSH on a remote server. You may lose your remote connection.

---

# PART C: RUNTIME AND PERMANENT CONFIGURATION

## 15. What is runtime configuration?

Runtime configuration means firewall rules currently active in memory.

For example:

```bash
sudo firewall-cmd --add-service=http
```

This adds HTTP to the running firewall configuration.

However, the change is not saved permanently.

If firewalld reloads or restarts, a runtime-only change may disappear.

## 16. What is permanent configuration?

Permanent configuration means rules saved so they can be loaded again when firewalld starts or reloads.

Example:

```bash
sudo firewall-cmd --permanent --add-service=http
```

This saves the HTTP rule in the permanent configuration.

You must reload firewalld to apply the saved rule to the running configuration:

```bash
sudo firewall-cmd --reload
```

## 17. Runtime versus permanent

| Command | Meaning |
|---|---|
| `--add-service=http` | Adds HTTP to runtime configuration. |
| `--permanent --add-service=http` | Saves HTTP in permanent configuration. |
| `--reload` | Loads permanent configuration into runtime. |
| `--runtime-to-permanent` | Saves current runtime configuration as permanent. |

### Recommended working method

When configuring a server, you can use:

```bash
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --reload
```

Verify:

```bash
sudo firewall-cmd --list-services
```

## 18. Check permanent configuration

```bash
sudo firewall-cmd --permanent --list-all
```

Check permanent services:

```bash
sudo firewall-cmd --permanent --list-services
```

Check permanent ports:

```bash
sudo firewall-cmd --permanent --list-ports
```

Compare these results with the runtime configuration to understand whether your changes have been saved and applied.

---

# PART D: OPENING AND CLOSING PORTS

## 19. Open a port

Suppose you have an application running on port 8080.

Allow TCP port 8080:

```bash
sudo firewall-cmd --add-port=8080/tcp
```

Make it permanent:

```bash
sudo firewall-cmd --permanent --add-port=8080/tcp
sudo firewall-cmd --reload
```

Check:

```bash
sudo firewall-cmd --query-port=8080/tcp
```

## 20. Open a UDP port

Example: allow UDP port 5353.

```bash
sudo firewall-cmd --permanent --add-port=5353/udp
sudo firewall-cmd --reload
```

## 21. Open a range of ports

Suppose you need TCP ports from 8000 to 8100.

```bash
sudo firewall-cmd --permanent --add-port=8000-8100/tcp
sudo firewall-cmd --reload
```

## 22. Remove a port

Remove port 8080:

```bash
sudo firewall-cmd --permanent --remove-port=8080/tcp
sudo firewall-cmd --reload
```

Remove a port range:

```bash
sudo firewall-cmd --permanent --remove-port=8000-8100/tcp
sudo firewall-cmd --reload
```

## 23. List allowed ports

```bash
firewall-cmd --list-ports
```

List allowed ports in a particular zone:

```bash
firewall-cmd --zone=public --list-ports
```

---

# PART E: WORKING WITH SPECIFIC ZONES

## 24. Add a service to a specific zone

For example, allow HTTP in the public zone:

```bash
sudo firewall-cmd --zone=public --permanent --add-service=http
```

Apply:

```bash
sudo firewall-cmd --reload
```

Verify:

```bash
sudo firewall-cmd --zone=public --list-services
```

## 25. Add a port to a specific zone

Allow port 8080 in the public zone:

```bash
sudo firewall-cmd --zone=public --permanent --add-port=8080/tcp
```

Reload:

```bash
sudo firewall-cmd --reload
```

Verify:

```bash
sudo firewall-cmd --zone=public --list-ports
```

## 26. Assign a network interface to a zone

First, identify your network interfaces:

```bash
ip address
```

Or:

```bash
nmcli device status
```

Check active zones:

```bash
firewall-cmd --get-active-zones
```

Assign an interface to the internal zone:

```bash
sudo firewall-cmd --zone=internal --change-interface=ens160 --permanent
```

Replace `ens160` with your actual interface name.

Reload:

```bash
sudo firewall-cmd --reload
```

Verify:

```bash
firewall-cmd --get-active-zones
```

**Important:** When changing the zone of a network interface, understand the network impact first, especially on remote machines.

---

# PART F: RICH RULES

## 27. What is a rich rule?

A rich rule allows you to create more detailed firewall rules than ordinary service and port rules.

For example, you can:

- Allow a port only from a particular IP address.
- Block traffic from a specific IP address.
- Allow a service from a particular network.
- Log matching traffic.
- Apply rate limits.

## 28. Allow an IP address to access SSH

Suppose you want only the address `192.168.1.50` to be allowed by this rule to access SSH.

```bash
sudo firewall-cmd --permanent --zone=public \
--add-rich-rule='rule family="ipv4" source address="192.168.1.50" service name="ssh" accept'
```

Reload:

```bash
sudo firewall-cmd --reload
```

This adds an allow rule for that source. It does not automatically remove other existing SSH allow rules.

## 29. Block an IP address

Example: block traffic from `192.168.1.100`.

```bash
sudo firewall-cmd --permanent --zone=public \
--add-rich-rule='rule family="ipv4" source address="192.168.1.100" drop'
```

Reload:

```bash
sudo firewall-cmd --reload
```

## 30. Allow a port only from a particular IP

Example: allow TCP port 8080 from `192.168.1.50`.

```bash
sudo firewall-cmd --permanent --zone=public \
--add-rich-rule='rule family="ipv4" source address="192.168.1.50" port port="8080" protocol="tcp" accept'
```

Reload:

```bash
sudo firewall-cmd --reload
```

## 31. Remove a rich rule

Use the same rule definition with `--remove-rich-rule`.

Example:

```bash
sudo firewall-cmd --permanent --zone=public \
--remove-rich-rule='rule family="ipv4" source address="192.168.1.100" drop'
```

Reload:

```bash
sudo firewall-cmd --reload
```

List rich rules:

```bash
sudo firewall-cmd --list-rich-rules
```

---

# PART G: MASQUERADING AND FORWARDING

## 32. What is masquerading?

Masquerading is a form of source network address translation (SNAT).

It allows machines behind a Linux system to access an external network using the Linux system's outgoing address.

For example:

```text
Private network
      |
      v
Red Hat Linux router
      |
      v
Internet
```

The router translates the source addresses of outgoing traffic.

Check masquerading:

```bash
firewall-cmd --query-masquerade
```

Enable masquerading in the external zone:

```bash
sudo firewall-cmd --permanent --zone=external --add-masquerade
sudo firewall-cmd --reload
```

Verify:

```bash
firewall-cmd --zone=external --query-masquerade
```

Disable it:

```bash
sudo firewall-cmd --permanent --zone=external --remove-masquerade
sudo firewall-cmd --reload
```

Masquerading alone does not turn a Linux machine into a complete router. IP forwarding and appropriate routing rules must also be configured.

## 33. What is IP forwarding?

IP forwarding allows a Linux machine to pass packets between network interfaces.

Check:

```bash
sysctl net.ipv4.ip_forward
```

If the result is:

```text
net.ipv4.ip_forward = 0
```

IPv4 forwarding is disabled.

Enable it temporarily:

```bash
sudo sysctl -w net.ipv4.ip_forward=1
```

For persistent configuration, create a file:

```bash
sudo nano /etc/sysctl.d/99-ip-forward.conf
```

Add:

```ini
net.ipv4.ip_forward = 1
```

Apply:

```bash
sudo sysctl --system
```

Only enable forwarding when your system is intended to route traffic.

---

# PART H: OTHER IMPORTANT FIREWALL-CMD OPTIONS

## 34. Important commands

| Option | Purpose |
|---|---|
| `--state` | Checks whether firewalld is running. |
| `--get-zones` | Lists available zones. |
| `--get-default-zone` | Displays the default zone. |
| `--set-default-zone=ZONE` | Changes the default zone. |
| `--get-active-zones` | Shows active zones. |
| `--list-all` | Displays settings for the selected zone. |
| `--list-all-zones` | Displays all zone settings. |
| `--get-services` | Lists predefined services. |
| `--list-services` | Lists allowed services in a zone. |
| `--list-ports` | Lists allowed ports. |
| `--add-service=NAME` | Allows a service. |
| `--remove-service=NAME` | Removes an allowed service. |
| `--add-port=PORT/PROTOCOL` | Allows a port. |
| `--remove-port=PORT/PROTOCOL` | Removes an allowed port. |
| `--permanent` | Saves a change in permanent configuration. |
| `--reload` | Applies permanent configuration. |
| `--runtime-to-permanent` | Saves runtime rules as permanent. |
| `--check-config` | Checks permanent configuration validity. |
| `--query-service=NAME` | Checks whether a service is allowed. |
| `--query-port=PORT/PROTOCOL` | Checks whether a port is allowed. |
| `--query-masquerade` | Checks masquerading status. |
| `--panic-on` | Enables panic mode. |
| `--panic-off` | Disables panic mode. |

## 35. Temporary firewall rules

You can add a temporary rule that automatically expires.

Example: allow TCP port 8080 for 60 seconds.

```bash
sudo firewall-cmd --add-port=8080/tcp --timeout=60
```

After the timeout expires, the rule is removed from runtime configuration.

This is useful for temporary access during troubleshooting.

## 36. Panic mode

Panic mode blocks network traffic according to firewalld's panic-mode behavior.

Enable:

```bash
sudo firewall-cmd --panic-on
```

Check:

```bash
sudo firewall-cmd --query-panic
```

Disable:

```bash
sudo firewall-cmd --panic-off
```

**Warning:** Panic mode can interrupt network access, including SSH. Do not experiment with it on a remote server unless you have another way to recover access.

---

# PART I: FIREWALL CONFIGURATION FILES

## 37. Important firewalld locations

| Path | Purpose |
|---|---|
| `/etc/firewalld/firewalld.conf` | Main firewalld configuration. |
| `/etc/firewalld/zones/` | Local and administrator-managed zone definitions. |
| `/etc/firewalld/services/` | Locally defined service definitions. |
| `/etc/firewalld/policies/` | Policy configuration. |
| `/usr/lib/firewalld/zones/` | System-provided zone definitions. |
| `/usr/lib/firewalld/services/` | System-provided service definitions. |

Use the `/etc/firewalld/` directory for local configuration.

Avoid editing files under `/usr/lib/firewalld/` because they are supplied by installed packages and may be replaced during updates.

## 38. Inspect the main configuration

```bash
sudo cat /etc/firewalld/firewalld.conf
```

This file contains general firewalld settings.

## 39. Inspect zone definitions

```bash
ls /etc/firewalld/zones/
```

Inspect the public zone if a local definition exists:

```bash
sudo cat /etc/firewalld/zones/public.xml
```

If the file does not exist locally, the zone may be using its system-provided definition.

## 40. Inspect predefined services

```bash
ls /usr/lib/firewalld/services/
```

For example:

```bash
cat /usr/lib/firewalld/services/ssh.xml
```

A service definition describes the ports and protocols associated with a service.

## 41. Create a custom service

Suppose your application uses TCP port 9000.

Create a custom service:

```bash
sudo nano /etc/firewalld/services/myapp.xml
```

Add:

```xml
<?xml version="1.0" encoding="utf-8"?>
<service>
  <short>My Application</short>
  <description>Custom application service on TCP port 9000</description>
  <port protocol="tcp" port="9000"/>
</service>
```

Reload firewalld:

```bash
sudo firewall-cmd --reload
```

Check that the service is available:

```bash
firewall-cmd --get-services
```

Allow it permanently:

```bash
sudo firewall-cmd --permanent --add-service=myapp
sudo firewall-cmd --reload
```

Verify:

```bash
sudo firewall-cmd --list-services
```

---

# PART J: TROUBLESHOOTING

## 42. Check firewall status

```bash
sudo systemctl status firewalld
```

Check the firewall itself:

```bash
sudo firewall-cmd --state
```

## 43. Check whether a port is listening

A firewall rule does not create an application or make an application listen.

For example, opening port 8080 does not automatically start a web server.

Check listening ports:

```bash
sudo ss -tulnp
```

Check a specific port:

```bash
sudo ss -tulnp | grep 8080
```

If nothing is listening on port 8080, you need to start or configure the application.

## 44. Check the firewall rule

```bash
sudo firewall-cmd --list-all
```

Check a specific port:

```bash
sudo firewall-cmd --query-port=8080/tcp
```

Check a service:

```bash
sudo firewall-cmd --query-service=http
```

## 45. Check firewalld logs

```bash
sudo journalctl -u firewalld
```

Follow logs:

```bash
sudo journalctl -u firewalld -f
```

Check recent messages:

```bash
sudo journalctl -u firewalld --since "30 minutes ago"
```

## 46. Validate configuration

```bash
sudo firewall-cmd --check-config
```

If the permanent configuration contains an invalid setting, this command can report the problem.

## 47. Reload the firewall

```bash
sudo firewall-cmd --reload
```

A reload applies permanent configuration and replaces the runtime configuration with it. Runtime-only changes that were not saved can be lost.

---

# PART K: PRACTICAL LABS

## Lab 1: Allow SSH

Check the active zone:

```bash
firewall-cmd --get-active-zones
```

Allow SSH permanently in the public zone:

```bash
sudo firewall-cmd --permanent --zone=public --add-service=ssh
```

Reload:

```bash
sudo firewall-cmd --reload
```

Verify:

```bash
sudo firewall-cmd --zone=public --list-services
```

## Lab 2: Allow HTTP and HTTPS

```bash
sudo firewall-cmd --permanent --zone=public --add-service=http
sudo firewall-cmd --permanent --zone=public --add-service=https
sudo firewall-cmd --reload
```

Verify:

```bash
sudo firewall-cmd --zone=public --list-services
```

## Lab 3: Allow a development application

Suppose your application is listening on TCP port 8000.

```bash
sudo firewall-cmd --permanent --zone=public --add-port=8000/tcp
sudo firewall-cmd --reload
```

Verify:

```bash
sudo firewall-cmd --zone=public --query-port=8000/tcp
```

## Lab 4: Remove the application port

```bash
sudo firewall-cmd --permanent --zone=public --remove-port=8000/tcp
sudo firewall-cmd --reload
```

Verify:

```bash
sudo firewall-cmd --zone=public --query-port=8000/tcp
```

Expected:

```text
no
```

## Lab 5: Allow SSH from a specific IP

Add a rich rule allowing SSH from `192.168.1.50`:

```bash
sudo firewall-cmd --permanent --zone=public \
--add-rich-rule='rule family="ipv4" source address="192.168.1.50" service name="ssh" accept'
```

Remember: this does not automatically restrict SSH to that address if another rule already allows SSH from other sources.

## Lab 6: Create a custom service

Create `myapp.xml`, define TCP port 9000, reload firewalld and allow the `myapp` service.

Verify it appears in the allowed service list.

---

# PART L: IMPORTANT SECURITY NOTES

1. Do not open every port just because an application needs network access.
2. Open only the ports required by your application.
3. Use the correct zone for each network.
4. Avoid using the `trusted` zone on public networks.
5. Keep SSH access available when administering remote servers.
6. Understand the difference between runtime and permanent changes.
7. Check whether an application is listening before troubleshooting its firewall rule.
8. Do not manage the same firewall rules independently through multiple conflicting tools.
9. Remember that firewalld rules do not replace application authentication and authorization.
10. Always verify the result after changing firewall configuration.

# 48. Final command reference

```bash
# Install
sudo dnf install firewalld -y

# Start and enable
sudo systemctl enable --now firewalld

# Check status
sudo firewall-cmd --state

# Display zones
sudo firewall-cmd --get-zones

# Display default zone
sudo firewall-cmd --get-default-zone

# Display active zones
sudo firewall-cmd --get-active-zones

# Display all rules in the default zone
sudo firewall-cmd --list-all

# Allow HTTP permanently
sudo firewall-cmd --permanent --add-service=http

# Allow HTTPS permanently
sudo firewall-cmd --permanent --add-service=https

# Allow TCP port 8080 permanently
sudo firewall-cmd --permanent --add-port=8080/tcp

# Apply permanent changes
sudo firewall-cmd --reload

# List allowed services
sudo firewall-cmd --list-services

# List allowed ports
sudo firewall-cmd --list-ports

# Remove HTTP
sudo firewall-cmd --permanent --remove-service=http

# Remove port 8080
sudo firewall-cmd --permanent --remove-port=8080/tcp

# Check configuration
sudo firewall-cmd --check-config

# View logs
sudo journalctl -u firewalld
```

## 49. The most important concepts to remember

- **firewalld:** The firewall management service.
- **firewall-cmd:** The command used to manage firewalld.
- **Zone:** A group of firewall rules for a network trust level.
- **Service:** A predefined set of ports and protocols for an application.
- **Port:** A network communication endpoint.
- **Runtime:** Rules currently active in memory.
- **Permanent:** Rules saved for future reloads and restarts.
- **Rich rule:** A more detailed firewall rule with conditions such as source address.
- **Masquerading:** Source address translation used for network sharing and routing.
- **IP forwarding:** Allows a Linux machine to pass traffic between networks.
