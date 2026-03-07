# Firewall

A **firewall** is a network security system that **monitors and controls incoming and outgoing network traffic based on predefined security rules**. Its core job is to act as a **barrier between a trusted internal network and untrusted external networks**, typically the internet.

Think of it like a **security gate for a network**. Every packet that tries to enter or leave must pass through this gate, and the firewall decides whether the packet should be **allowed, blocked, or inspected further**.

---

### 1. Why Firewalls Exist

When a device connects to the internet, it exposes **ports, services, and protocols** that attackers can target. Without any filtering, malicious traffic could reach internal systems directly.

A firewall provides:

• **Access control** – Only approved traffic is allowed

• **Attack prevention** – Blocks suspicious or malicious packets

• **Network segmentation** – Isolates parts of a network

• **Monitoring and logging** – Tracks traffic behavior

Example:

If your computer runs a web server on **port 80**, a firewall rule might say:

* Allow: TCP traffic to port 80
* Block: all other inbound traffic

---

### 2. Where Firewalls Sit in a Network

Typical placement:

```
Internet
   |
[ Firewall ]
   |
Internal Network (LAN)
   |
User Devices / Servers
```

All traffic entering or leaving the internal network must pass through the firewall.

Organizations often deploy **multiple firewalls**:

* Perimeter firewall (internet edge)
* Internal firewalls (between network segments)
* Host-based firewalls (on individual machines)

---

### 3. Basic Idea: Packet Filtering

Network communication happens through **packets**. Each packet contains metadata such as:

* Source IP
* Destination IP
* Source port
* Destination port
* Protocol (TCP/UDP/ICMP)

A firewall evaluates these fields against **rules**.

Example rule table:

| Rule | Source   | Destination | Port | Action |
| ---- | -------- | ----------- | ---- | ------ |
| 1    | Any      | Web Server  | 80   | Allow  |
| 2    | Any      | Internal DB | 3306 | Block  |
| 3    | Internal | Any         | Any  | Allow  |

The firewall checks packets sequentially and applies the first matching rule.

---

### 4. Types of Firewalls

#### 1. Packet Filtering Firewall

The **simplest type**.

It only checks **packet headers**:

* IP addresses
* Ports
* Protocol

Example decision:

```
Allow TCP packets from 192.168.1.5 → port 443
```

Fast but **cannot inspect payloads**.

---

#### 2. Stateful Inspection Firewall

This is the **most common traditional firewall**.

It keeps track of **active connections** in a **state table**.

Example:

1. Your browser sends request to a web server
2. Firewall records this connection
3. Response packets are automatically allowed

Without state tracking, response packets might be blocked.

---

#### 3. Application Layer Firewall (Proxy Firewall)

Works at **Layer 7 (application layer)**.

Instead of forwarding packets directly, it **acts as an intermediary**.

Example flow:

```
Client → Firewall Proxy → Web Server
```

The firewall can inspect:

* HTTP requests
* URLs
* file uploads
* malware

More secure but slower.

---

#### 4. Next-Generation Firewall (NGFW)

Modern enterprise firewalls combine multiple capabilities:

* Deep packet inspection
* Intrusion detection/prevention
* application awareness
* malware filtering
* SSL/TLS inspection
* user identity integration

These firewalls can detect things like:

* botnet traffic
* ransomware command channels
* suspicious application behavior

---

### 5. Hardware vs Software Firewalls

**Hardware Firewall**

A dedicated network device placed at the network boundary.

Examples:

* enterprise gateways
* router firewalls

Advantages:

* protects entire network
* high performance

---

**Software Firewall**

Runs on individual devices.

Examples:

* OS firewall on laptops
* server firewall rules

Advantages:

* device-level control
* protects even outside the office network

---

### 6. Host-Based Firewall Example

On a Linux system using `iptables`:

```
Allow SSH:
iptables -A INPUT -p tcp --dport 22 -j ACCEPT

Block everything else:
iptables -A INPUT -j DROP
```

Meaning:

* SSH allowed
* all other incoming packets blocked

---

### 7. Example Scenario

Suppose an organization has:

* web server (port 443)
* database server (port 5432)
* internal users

Firewall rules might be:

1. Allow internet → web server (443)
2. Block internet → database server
3. Allow web server → database server
4. Allow internal users → internet

This protects the database from direct exposure.

---

### 8. Relationship to TLS / HTTPS

A firewall may:

* allow or block HTTPS traffic (port 443)
* inspect encrypted traffic (TLS inspection in NGFW)
* block suspicious TLS connections

So in practice:

```
Client → Firewall → Web Server
        (allows HTTPS)
```

---

### 9. Limitations of Firewalls

Firewalls cannot stop everything.

They cannot prevent:

* insider attacks
* malware inside allowed traffic
* social engineering
* attacks over allowed ports (like HTTP exploits)

That’s why they are used with:

* IDS/IPS
* endpoint security
* authentication systems
* zero trust architecture

