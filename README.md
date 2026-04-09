# 🌐 OSPF Multi-Router Network Project

## 📌 Overview
This project demonstrates the configuration of **OSPF (Open Shortest Path First)** routing across multiple routers in Cisco Packet Tracer. The network consists of three routers connected linearly, with PCs on different networks communicating through dynamic routing.

### Topology Includes:

- Router0 (Left)
- Router4 (Middle)
- Router2 (Right)
- PC0, PC1, PC2

---

## 🖼️ Network Topology
![Topology](topology.png)

---

## 🧠 Objectives
- Configure OSPF on multiple routers
- Advertise networks using OSPF
- Enable end-to-end connectivity between PCs
- Verify routing using ping and routing tables

---

## 🌐 IP Addressing Scheme

| Device | Interface | IP Address     | Subnet Mask     |
|--------|----------|----------------|------------------|
| PC0    | NIC      | 192.168.1.10   | 255.255.255.0    |
| PC1    | NIC      | 192.168.2.10   | 255.255.255.0    |
| PC2    | NIC      | 192.168.3.10   | 255.255.255.0    |

---

## ⚙️ Configuration Steps

### 🔹 Router0

enable

configure terminal

interface fa0/0
ip address 192.168.1.1 255.255.255.0
no shutdown

interface s0/0/0
ip address 10.0.0.1 255.255.255.252
no shutdown

router ospf 1
network 192.168.1.0 0.0.0.255 area 0
network 10.0.0.0 0.0.0.3 area 0

### 🔹 Router4

enable

configure terminal

interface fa0/0
ip address 192.168.2.1 255.255.255.0
no shutdown

interface s0/0/0
ip address 10.0.0.2 255.255.255.252
no shutdown

interface s0/0/1
ip address 10.0.0.5 255.255.255.252
clock rate 64000
no shutdown

router ospf 1
network 192.168.2.0 0.0.0.255 area 0
network 10.0.0.0 0.0.0.3 area 0
network 10.0.0.4 0.0.0.3 area 0

### 🔹 Router2

enable

configure terminal

interface fa0/0
ip address 192.168.3.1 255.255.255.0
no shutdown

interface s0/0/1
ip address 10.0.0.6 255.255.255.252
no shutdown

router ospf 1
network 192.168.3.0 0.0.0.255 area 0
network 10.0.0.4 0.0.0.3 area 0

---

## 🧪 Testing & Verification

Use the following commands on any PC:

ping 192.168.3.10
ping 192.168.2.10

Expected Result:
- First ping may fail (ARP resolution)
- Subsequent pings succeed
- Full connectivity across all networks

---

## 🛠️ Troubleshooting / Resolution

- Ensure all interfaces are no shutdown
- Verify correct IP addresses on all interfaces
- Confirm OSPF networks match configured subnets
- Make sure all routers are in area 0

---

## 🧠 Skills Demonstrated

- OSPF dynamic routing configuration
- Multi-router network design
- Subnetting and IP addressing
- CLI-based network troubleshooting
- Routing table and neighbor verification

---

## 🚀 Key Takeaway

OSPF allows routers to automatically share routing information, eliminating the need for static routes. By correctly configuring interfaces and advertising networks in the same OSPF area, full communication between separate LANs is achieved. Proper serial configuration and addressing are essential, and initial ping delays are normal due to ARP resolution.
