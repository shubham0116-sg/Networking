# Cisco Packet Tracer – Networking Practical Report

## 1. Introduction

Cisco Packet Tracer is a network simulation tool developed by Cisco that allows students and networking professionals to design, configure, and troubleshoot computer networks in a virtual environment.

In this practical project, I performed nine networking experiments using Cisco Packet Tracer versions 9.0.1.0858 and 8.2.2.0400.

The main objective of this project was to understand different networking concepts, including static routing, default routing, OSPF, inter-VLAN routing, DHCP, Static NAT, and PAT NAT.

During these practicals, I worked with routers, switches, PCs, VLANs, serial connections, and network configurations. I also examined device configurations, IP addressing, routing methods, and network connectivity.

## 2. Software and Technologies Used

The following tools and technologies were used:

1. **Cisco Packet Tracer:** For designing and simulating network topologies.
2. **Routers:** For connecting different networks and forwarding packets.
3. **Switches:** For connecting devices within local networks.
4. **PCs:** For testing network communication.
5. **VLAN:** For logically separating network departments.
6. **OSPF:** For dynamic routing between routers.
7. **DHCP:** For automatically assigning IP addresses.
8. **NAT:** For translating private IP addresses into public IP addresses.

## 3. Practical Experiments

### Practical 1: Static Routing and OSPF

**Aim:** To understand routing between multiple routers and LAN networks using OSPF.

**Network Topology:**
- 6 routers
- 4 LAN networks
- Multiple connected devices
- OSPF Area 0

**Procedure:**
1. Created a network topology using six routers.
2. Connected routers and LAN networks.
3. Configured IP addresses on router interfaces.
4. Enabled OSPF routing.
5. Assigned all participating routers to Area 0.
6. Advertised the connected networks through OSPF.
7. Examined the routing configuration.

**Observation:**

The saved configuration showed OSPF Area 0 configured across the network.

**Result:**

Successfully studied dynamic routing using OSPF and understood how routers exchange routing information.

**Note:** Although this practical is named Static Routing, the saved Packet Tracer configuration contains OSPF rather than static routes.

### Practical 2: Default Routing

**Aim:** To understand how default routes forward packets to a next-hop router when no specific routing entry is available.

**Network Topology:**
- 2 routers
- Connected LAN networks
- Default route configuration

**Procedure:**
1. Created a topology using two routers.
2. Connected the routers and end devices.
3. Configured IP addresses on router interfaces.
4. Configured default routing.
5. Examined the saved routing configuration.
6. Prepared connectivity checks between the networks.

**Observation:**

The saved configuration contained default route entries. However, some IP addressing and cabling inconsistencies were identified.

**Result:**

Studied the concept of default routing and understood how a router uses a default route to forward traffic when a more specific route is unavailable.

**Note:** IP addressing and cabling should be corrected and connectivity verified in Packet Tracer before final submission.

### Practical 3: Inter-VLAN Routing

**Aim:** To enable communication between different VLANs using Router-on-a-Stick configuration.

**Network Topology:**
- 1 router
- 1 switch
- 3 VLANs
- Multiple end devices

**Procedure:**
1. Created a network topology using a router and switch.
2. Created three VLANs on the switch.
3. Assigned switch ports to their respective VLANs.
4. Configured a trunk link between the switch and router.
5. Created router subinterfaces.
6. Assigned IP addresses to the subinterfaces.
7. Configured 802.1Q encapsulation.
8. Prepared inter-VLAN connectivity tests.

**Observation:**

Three VLANs were configured with Router-on-a-Stick routing. The router subinterfaces were used as gateways for the respective VLANs.

**Result:**

Successfully studied the inter-VLAN routing configuration and understood how devices in different VLANs can communicate through a router.

### Practical 4: Static and Default Routing

**Aim:** To understand static and default routing between multiple networks using a hub-and-spoke topology.

**Network Topology:**
- Multiple routers
- Serial connections
- Hub-and-spoke architecture
- Different LAN networks

**Procedure:**
1. Designed a hub-and-spoke network topology.
2. Connected routers using serial links.
3. Configured IP addresses on router interfaces.
4. Configured static routes for specific destination networks.
5. Configured default routes where required.
6. Examined the routing configurations.
7. Prepared connectivity tests between LAN networks.

**Observation:**

The saved configurations demonstrated static and default routing over serial connections.

**Result:**

Studied how static and default routes can be used to communicate between multiple networks in a hub-and-spoke topology.

**Note:** The DCE end of the serial connection should be identified and the required clock rate verified in Packet Tracer.

### Practical 5: Routing Without Trunk

**Aim:** To understand inter-VLAN routing without using a trunk connection.

**Network Topology:**
- 1 router
- 1 switch
- 3 VLANs
- Separate router interfaces for VLANs

**Procedure:**
1. Created a network using a router and switch.
2. Configured three VLANs on the switch.
3. Assigned switch ports to their respective VLANs.
4. Connected each VLAN to a separate physical router interface.
5. Configured IP addresses on router interfaces.
6. Configured the appropriate default gateway on end devices.
7. Prepared communication tests between VLANs.

**Observation:**

The saved configuration used separate physical router interfaces instead of a single trunk link for inter-VLAN communication.

**Result:**

Understood how inter-VLAN routing can be implemented without Router-on-a-Stick trunk configuration.

### Practical 6: DHCP With LAN and VLAN

**Aim:** To configure DHCP services on a router for automatically assigning IP addresses to devices across multiple VLANs.

**Network Topology:**
- Router
- Switch
- Multiple VLANs
- DHCP configuration
- Connected end devices

**Procedure:**
1. Designed a network containing multiple VLANs.
2. Configured VLANs on the switch.
3. Configured trunk communication between the router and switch.
4. Created router subinterfaces for the VLANs.
5. Configured DHCP pools on the router.
6. Defined network addresses and default gateways.
7. Configured PCs to obtain IP addresses automatically.
8. Prepared DHCP allocation verification.

**Observation:**

The saved router configuration contained DHCP pools associated with the configured LAN/VLAN networks.

**Result:**

Studied how a router can provide DHCP services and automatically assign IP addresses to devices across multiple VLANs.

### Practical 7: DHCP Without VLAN

**Aim:** To configure DHCP services in a single LAN without using VLANs.

**Network Topology:**
- 1 router
- 1 LAN network
- Multiple PCs
- DHCP configuration

**Procedure:**
1. Created a simple LAN topology.
2. Connected PCs to a switch.
3. Connected the switch to a router.
4. Configured the router's LAN interface.
5. Created a DHCP address pool.
6. Configured the network and default gateway.
7. Enabled automatic IP configuration on PCs.
8. Prepared connectivity and DHCP verification.

**Observation:**

The saved configuration demonstrated DHCP functionality for a single LAN network without VLAN segmentation.

**Result:**

Understood how DHCP automatically assigns IP addresses and network settings to devices in a basic LAN environment.

### Practical 8: Static NAT

**Aim:** To understand one-to-one Network Address Translation between private and public IP addresses.

**Network Topology:**
- Router
- Inside LAN
- Outside network
- Static NAT configuration

**Procedure:**
1. Created a network topology containing inside and outside networks.
2. Configured IP addresses on router interfaces.
3. Identified inside and outside NAT interfaces.
4. Configured static NAT mapping.
5. Associated a private IP address with a public IP address.
6. Examined the saved NAT configuration.
7. Prepared NAT translation verification.

**Observation:**

The saved configuration contained static NAT mappings between inside local and inside global IP addresses.

**Result:**

Studied one-to-one NAT and understood how private IP addresses can be mapped to public IP addresses.

### Practical 9: PAT NAT (NAT Overload)

**Aim:** To understand Port Address Translation and how multiple devices can share a single public IP address.

**Network Topology:**
- Router
- Inside LAN
- Outside network
- PAT NAT configuration

**Procedure:**
1. Designed a network containing multiple internal devices.
2. Configured router interfaces.
3. Identified inside and outside NAT interfaces.
4. Created an access control list to identify permitted internal addresses.
5. Configured NAT overload.
6. Examined the saved NAT configuration.
7. Prepared connectivity and translation verification.

**Observation:**

The saved configuration contained NAT overload settings that allow multiple internal devices to share an outside IP address by using different port numbers.

**Result:**

Studied PAT and understood how multiple private network devices can access external networks using a shared public IP address.

## 4. Summary of All Practicals

| No. | Practical | Main Concept |
|---|---|---|
| 01 | Static Routing (OSPF in saved file) | Dynamic Routing |
| 02 | Default Routing | Default Route |
| 03 | Inter-VLAN Routing | Router-on-a-Stick |
| 04 | Static and Default Routing | Hub-and-Spoke |
| 05 | Routing Without Trunk | Physical Interface Routing |
| 06 | DHCP With LAN | DHCP With VLANs |
| 07 | DHCP Without VLAN | DHCP in Single LAN |
| 08 | Static NAT | One-to-One NAT |
| 09 | PAT NAT | NAT Overload |

## 5. Key Learning Outcomes

After completing these nine practical experiments, I gained practical knowledge of:

1. Understanding how routers forward packets between networks.
2. Configuring static and default routes.
3. Understanding dynamic routing using OSPF.
4. Creating and configuring VLANs.
5. Implementing inter-VLAN routing.
6. Understanding trunk and non-trunk routing methods.
7. Configuring DHCP services on routers.
8. Understanding automatic IP address allocation.
9. Implementing Static NAT and PAT.
10. Understanding network topology and device connectivity.
11. Reading router configurations and identifying configuration issues.
12. Performing basic network troubleshooting.

## 6. Configuration Verification and Testing

The Packet Tracer project files were examined to understand the saved device configurations, IP settings, network connections, and command history.

The following commands can be used to verify the practical configurations in Packet Tracer:

| Command | Purpose |
|---|---|
| `show running-config` | Display router configuration |
| `show ip interface brief` | Check interface status and IP addresses |
| `show ip route` | Examine routing table |
| `show ip ospf neighbor` | Verify OSPF neighbors |
| `show vlan brief` | Display VLAN information |
| `show interfaces trunk` | Check trunk connections |
| `show ip dhcp binding` | View DHCP-assigned addresses |
| `show ip nat translations` | View NAT translations |
| `ping` | Test network connectivity |
| `tracert` | Trace the network path |

**Important:** These commands are for live verification. Saved `.pkt` configurations alone do not prove successful ping responses, active DHCP leases, routing-table entries, or NAT translations.

## 7. Repository Contents

This GitHub repository contains nine Cisco Packet Tracer practical projects.

Each practical folder includes:

- `REPORT.md` – Detailed practical documentation.
- `.pkt` file – Original Cisco Packet Tracer project.
- Network topology and device configurations.
- Practical observations and results.

## 8. Important Notes and Corrections

During the examination of the saved Packet Tracer projects, the following points were identified:

1. Practical 01 is named Static Routing, but the saved configuration uses OSPF Area 0.
2. Practical 02 contains some IP addressing and cabling inconsistencies that require correction.
3. Practicals 06, 07, and 08 contain command history from earlier experiments. Only the final saved configuration is considered.
4. Practical 04 requires verification of the DCE end of the serial connection and its clock rate.
5. Live connectivity, routing, DHCP, and NAT results must be tested separately in Packet Tracer.

## 9. Conclusion

This Cisco Packet Tracer project provided hands-on experience with important computer networking concepts and configurations.

By completing these nine practical experiments, I learned how to configure routers, switches, VLANs, routing protocols, DHCP services, and NAT.

I also developed an understanding of how different networks communicate, how IP addresses are assigned, and how routing allows devices in separate networks to exchange data.

Overall, this project strengthened my networking fundamentals and improved my practical understanding of network configuration, troubleshooting, and infrastructure design.

## 10. Disclaimer

This project was created for educational purposes as part of my networking and cybersecurity learning.

All network topologies and configurations were designed and tested or prepared for testing using Cisco Packet Tracer.

The project is intended to demonstrate networking concepts in a simulated lab environment and does not represent a production network deployment.

**Project Purpose:** To develop practical networking skills through router configuration, switching, VLAN implementation, routing protocols, DHCP, and NAT using Cisco Packet Tracer.
