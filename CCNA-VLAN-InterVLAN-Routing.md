# CCNA Enterprise — VLAN Configuration and Inter-VLAN Routing

**Author:** Nihad Baghirov  
**Track:** CCNA Enterprise Networking  
**Topic:** VLANs, Access Ports, Inter-VLAN Routing, and Broadcast Domains

---

## 1. Lab Overview

This lab focuses on configuring **Virtual Local Area Networks (VLANs)** and enabling communication between different VLANs through a router.

The network is divided into three VLANs. Each VLAN uses a separate IPv4 subnet and its own default gateway. The router provides inter-VLAN routing through three physical interfaces, with one interface assigned to each VLAN.

The lab also verifies connectivity using ping tests and demonstrates how VLANs separate broadcast domains.

## 2. Network Topology

![CCNA Enterprise network topology](images/vlan-intervlan/topology.png)

*Figure 1. Packet Tracer network topology with three VLANs.*

## 3. Lab Objectives

- Configure PCs with IPv4 addresses, subnet masks, and default gateways.
- Assign each VLAN gateway the last usable address in its subnet.
- Connect router R1 to switch SW1 using three physical links.
- Configure one router interface for each VLAN.
- Create and name VLANs on SW1.
- Assign switch access ports to the appropriate VLANs.
- Verify inter-VLAN connectivity using ping.
- Verify that broadcast traffic remains within its VLAN.

## 4. VLAN and IP Addressing Plan

| VLAN | Name | Network | Default Gateway | Assigned Hosts |
|---|---|---|---|---|
| 10 | Engineering | `10.0.0.0/26` | `10.0.0.62` | PC1, PC2 |
| 20 | HR | `10.0.0.64/26` | `10.0.0.126` | PC3, PC4 |
| 30 | Sales | `10.0.0.128/26` | `10.0.0.190` | PC5, PC6 |

**Subnet mask:** `255.255.255.192` (`/26`)

## 5. Step 1 — Configure PC IPv4 Settings

Each PC was configured with an IPv4 address from its assigned VLAN subnet. The default gateway was set to the last usable IP address of that subnet.

| Device | IPv4 Address | Subnet Mask | Default Gateway |
|---|---|---|---|
| PC1 | `10.0.0.1` | `255.255.255.192` | `10.0.0.62` |
| PC2 | `10.0.0.2` | `255.255.255.192` | `10.0.0.62` |
| PC3 | `10.0.0.65` | `255.255.255.192` | `10.0.0.126` |
| PC4 | `10.0.0.66` | `255.255.255.192` | `10.0.0.126` |
| PC5 | `10.0.0.129` | `255.255.255.192` | `10.0.0.190` |
| PC6 | `10.0.0.130` | `255.255.255.192` | `10.0.0.190` |

### PC Configuration Evidence

The uploaded screenshots below show the IPv4 settings for PC2 through PC6. The initial topology and connectivity screenshots also show PC1 in the lab.

| PC2 | PC3 |
|---|---|
| ![PC2 IPv4 configuration](images/vlan-intervlan/pc2-ip-configuration.png) | ![PC3 IPv4 configuration](images/vlan-intervlan/pc3-ip-configuration.png) |

| PC4 | PC5 |
|---|---|
| ![PC4 IPv4 configuration](images/vlan-intervlan/pc4-ip-configuration.png) | ![PC5 IPv4 configuration](images/vlan-intervlan/pc5-ip-configuration.png) |

![PC6 IPv4 configuration](images/vlan-intervlan/pc6-ip-configuration.png)

*Figures 2–6. IPv4 address, subnet mask, and default gateway verification on end devices.*

## 6. Step 2 — Configure Router R1 Interfaces

R1 was configured with one physical interface for each VLAN subnet. Each interface acts as the default gateway for the devices in its VLAN.

```cisco
enable
configure terminal

interface gigabitEthernet 0/0
 ip address 10.0.0.62 255.255.255.192
 no shutdown
exit

interface gigabitEthernet 0/1
 ip address 10.0.0.126 255.255.255.192
 no shutdown
exit

interface gigabitEthernet 0/2
 ip address 10.0.0.190 255.255.255.192
 no shutdown
exit

end
```

All three router interfaces reached the `up/up` state after configuration.

![Router R1 interface configuration](images/vlan-intervlan/router-interface-configuration.png)

*Figure 7. R1 interface status and IPv4 address verification using `show ip interface brief`.*

## 7. Step 3 — Create VLANs on Switch SW1

The three VLANs were created and assigned descriptive names on SW1.

```cisco
enable
configure terminal

vlan 10
 name Engineering
exit

vlan 20
 name HR
exit

vlan 30
 name Sales
exit
```

Switch ports were assigned to their corresponding VLANs in access mode.

**Verification command:**

```cisco
show vlan brief
```

![SW1 VLAN configuration](images/vlan-intervlan/switch-vlan-configuration.png)

*Figure 8. VLAN database and assigned switch ports verified using `show vlan brief`.*

## 8. Step 4 — Verify Connectivity

Ping tests were used to verify communication between devices in different VLANs.

The recorded tests showed successful replies to `10.0.0.130` and `10.0.0.65`. One ping to `10.0.0.189` timed out.

### Ping Test Evidence

![Inter-VLAN ping test results — first capture](images/vlan-intervlan/ping-tests-01.png)

![Inter-VLAN ping test results — second capture](images/vlan-intervlan/ping-tests-02.png)

*Figures 9–10. Ping tests between hosts in different VLANs. The captures include successful replies and the recorded timeout to `10.0.0.189`.*

## 9. Step 5 — Verify Broadcast Domains

Broadcast testing confirmed that broadcast traffic remained within VLAN 10 and was not forwarded into VLAN 20 or VLAN 30.

This demonstrates that each VLAN is a separate Layer 2 broadcast domain.

The broadcast test is visible in the first ping evidence capture, where the broadcast address `10.0.0.63` is pinged from PC1. The screenshot shows responses from devices in the local VLAN.

![Broadcast test from PC1](images/vlan-intervlan/ping-tests-01.png)

*Figure 11. Broadcast-address test for VLAN 10.*

## 10. Commands Practiced

### Router configuration

```cisco
interface gigabitEthernet <number>
 ip address <ip-address> <subnet-mask>
 no shutdown
```

### VLAN creation and naming

```cisco
vlan <vlan-id>
 name <vlan-name>
```

### Switch access-port configuration

```cisco
interface <interface-id>
 switchport mode access
 switchport access vlan <vlan-id>
```

### Verification and PC commands

```cisco
show vlan brief
show ip interface brief
```

```text
ping <destination-ip>
ipconfig
```

## 11. Skills Practiced

- VLAN creation and naming
- Switch access-port configuration
- Router interface configuration
- IPv4 addressing and subnet masks
- Default gateway configuration
- Inter-VLAN connectivity testing
- Broadcast domain verification
- Basic network troubleshooting
- TTL observation during connectivity tests

## 12. What I Learned

In this lab, I practiced segmenting a network into multiple VLANs and enabling communication between them using a router with separate physical interfaces.

Key takeaways:

- Each VLAN represents a separate Layer 2 broadcast domain.
- Each VLAN requires an IP subnet and a suitable default gateway for inter-VLAN communication.
- A router can route traffic between VLANs when it has an interface configured in each VLAN's subnet.
- Routers do not forward Layer 2 broadcast traffic between these networks.
- Ping tests help verify end-to-end IP connectivity.

Before the router interfaces and PC default gateways were configured, communication between the VLANs failed. After configuration, inter-VLAN communication was successful in the recorded tests.

## 13. Lab Completion

**Status:** Completed

**Topics covered:**

- VLANs
- Access Ports
- Inter-VLAN Routing Using Physical Router Interfaces
- Broadcast Domains
- IPv4 Addressing
- Default Gateway Configuration
- Connectivity Verification

---

**Author:** Nihad Baghirov  
**Portfolio:** CCNA Enterprise Networking Labs

> **Repository structure:** Keep the `images/vlan-intervlan/` folder beside this Markdown file. The relative image links are already configured, so the screenshots will render in GitHub when the complete folder structure is uploaded.
