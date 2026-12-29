# COMPUTER NETWORKS – ASSIGNMENT 1 (CO1)

# TASK 01 – UNDERSTAND THE NETWORK AND ITS COMMUNICATION REQUIREMENTS

## A1.1 – IDENTIFY THE NETWORK COMPONENTS (3 MARKS)

### 1. Introduction

The university campus consists of an administrative block, engineering block, library, digital-learning centre, two student hostels and a central data centre. The network connects 600 wired desktop computers, 250 wireless devices during peak hours, network printers, laboratory systems, servers and wireless access points.

A computer network requires end devices, intermediary devices, network interface cards, transmission media and network software to establish communication and exchange information.

### 2. Network Components and Their Functions

**A. End Devices**

End devices are devices that originate or receive data in a network.

| Device | Role |
|---|---|
| Desktop computers | Allow students and staff to access network resources and applications. |
| Laptops | Provide portable access to network resources through wired or wireless connections. |
| Network printers | Receive print requests from connected computers and produce printed documents. |
| Servers | Store files, applications and databases and provide services to network users. |
| IoT devices | Collect and exchange monitoring data. |

**B. Intermediary Devices**

Intermediary devices connect end devices and forward data between different network segments.

| Device | Role |
|---|---|
| Switches | Connect multiple devices within a LAN and forward Ethernet frames using MAC addresses. |
| Routers | Connect different networks and forward IP packets between different subnets. |
| Wireless Access Points | Allow wireless devices such as laptops and smartphones to connect to the wired campus network. |

**C. Other Essential Network Components**

| Component | Function |
|---|---|
| Network Interface Card (NIC) | Provides a device with a network connection and a MAC address for communication. |
| Transmission Media | Carries data signals between devices through copper cables, optical fibre or wireless signals. |
| Network Software | Includes operating system network stacks, drivers, protocols, network management tools and client/server applications. |

### 3. Classification of Network Devices

| End Devices | Intermediary Devices |
|---|---|
| Desktop computers | Switches |
| Laptops | Routers |
| Network printers | Wireless access points |
| Servers | |
| IoT devices | |

End devices generate or receive network data, whereas intermediary devices connect network segments and forward data towards its destination.

### 4. How Hardware and Software Work Together

When a student accesses a file stored on the campus server, hardware and software work together through the following steps:

1. **User Request:** The student opens a file-sharing application on a laptop and requests a file from the campus server.

2. **Application and Protocol Processing:** The application generates the request. The operating system's network stack processes it using appropriate communication protocols.

3. **Encapsulation:** The protocol stack adds the necessary control information, such as transport and IP headers, and prepares Ethernet frames for transmission.

4. **NIC Transmission:** The Network Interface Card uses its MAC address to transmit the data as electrical, optical or wireless signals through the transmission medium.

5. **Network Forwarding:** The switch forwards the Ethernet frame towards the appropriate destination. Routers or Layer-3 switches forward packets between different campus subnets when required.

6. **Server Reception:** The campus server receives the data through its NIC. Its network stack performs decapsulation by removing the protocol headers.

7. **File Delivery:** The server processes the request and sends the requested file back to the student's laptop through the network.

Thus, hardware provides physical connectivity, while software and communication protocols control data transmission and processing.

### 5. Recommended Devices for Connecting a Laboratory LAN to the Campus Backbone

| Device | Recommended Role |
|---|---|
| Desktop computers | End devices used by students. |
| Gigabit Ethernet NICs | Provide network connectivity to laboratory computers. |
| Managed access switches | Connect laboratory computers and manage local network traffic. |
| Distribution switch | Aggregates traffic from laboratory access switches. |
| Optical fibre uplink | Connects the laboratory building to the campus backbone. |
| Router or Layer-3 switch | Provides communication between different campus subnets. |
| Network management software | Monitors network performance and assists in troubleshooting. |

**Justification:**

A managed switched Ethernet LAN provides dedicated full-duplex connections, reduces collisions and allows easier fault isolation. An optical fibre backbone provides high bandwidth, longer transmission distance and immunity to electromagnetic interference. This combination supports reliable communication and future campus expansion.

---

## A1.2 – CLASSIFY NETWORKS AND CONNECTIONS (2 MARKS)

### 1. Classification of Networks Based on Geographical Coverage

Computer networks can be classified according to their geographical coverage.

| Network Type | Full Form | Coverage | Example |
|---|---|---|---|
| PAN | Personal Area Network | Very short distance around an individual. | Bluetooth connection between a phone and laptop. |
| LAN | Local Area Network | A room, building or campus. | University's internal campus network. |
| MAN | Metropolitan Area Network | Covers a city or metropolitan area. | Network connecting university campuses across Chennai. |
| WAN | Wide Area Network | Covers large geographical areas, countries or continents. | Internet. |

**Campus Classification:**

The university's internal network is primarily a LAN because it connects computers and devices across multiple buildings within the campus.

If the university connects its campus network to external locations through a service-provider metropolitan or wide-area network, those external connections may involve MAN or WAN services.

The internal campus LAN is generally owned and managed by the institution, whereas external MAN/WAN connectivity may be provided by a telecommunications service provider.

### 2. Point-to-Point and Multipoint Connections

| Point-to-Point Connection | Multipoint Connection |
|---|---|
| Connects two devices through a dedicated communication link. | Allows multiple devices to share a communication link. |
| Provides a direct connection between two endpoints. | Bandwidth may be shared among connected devices. |
| Offers predictable communication when properly provisioned. | Performance depends on the number of active devices and contention. |
| Example: Dedicated fibre link between two campus buildings. | Example: Wireless access point serving multiple connected devices. |

### 3. Comparison of Wired and Wireless Access

| Criteria | Wired Connection | Wireless Connection |
|---|---|---|
| Mobility | Limited mobility because devices use cables. | Supports mobility within the coverage area. |
| Bandwidth | Generally provides stable and predictable bandwidth. | Bandwidth is shared and varies with radio conditions. |
| Reliability | More stable and less affected by radio interference. | Can experience interference, attenuation and signal fluctuations. |
| Installation Cost | Requires cables, connectors and installation work. | Reduces the need for individual device cabling but requires access points and supporting infrastructure. |
| User Density | Suitable for large numbers of fixed devices with adequate switching capacity. | Requires careful access-point placement and capacity planning in crowded areas. |

### 4. Recommended Connection Type for Each Campus Location

| Campus Location | Recommended Connection | Justification |
|---|---|---|
| Computer Laboratories | Wired Ethernet | Laboratory computers are stationary and require stable bandwidth, reliable connectivity and low interference during academic activities. |
| Library | Combination of wired Ethernet and Wi-Fi | Wired connections are suitable for fixed computers and printers, while Wi-Fi allows students to access the network using laptops and smartphones. |
| Student Hostels | Combination of fibre/copper infrastructure and Wi-Fi | Wi-Fi provides mobility and convenient access for students, while wired backbone and access connections provide reliable network connectivity. |

**Conclusion:**

A combination of wired and wireless networking is suitable for the university campus. Wired Ethernet should be used for fixed devices that require reliable and consistent performance, while Wi-Fi should be provided in locations where mobility and flexible connectivity are important.

---

## A1.3 – ESTIMATE THE REQUIRED LINK CAPACITY (2 MARKS)

### 1. Given Data

- Total number of systems = 40
- Average data transfer rate per active system = 3 Mbps
- Simultaneously active systems = 70%
- Available Ethernet uplink capacity = 100 Mbps
- Target maximum average utilisation = 70%

### 2. Calculate the Number of Active Systems

Number of active systems = Total systems × Simultaneous activity percentage

= 40 × 70/100

= 40 × 0.70

**Number of active systems = 28**

### 3. Calculate the Aggregate Offered Traffic

Aggregate offered traffic = Active systems × Average traffic per system

= 28 × 3 Mbps

**Aggregate offered traffic = 84 Mbps**

### 4. Evaluate Whether a 100 Mbps Uplink Is Adequate

Given uplink capacity = 100 Mbps

Maximum permitted utilisation = 70%

Maximum permitted traffic = 100 × 70/100

= 100 × 0.70

**Maximum permitted traffic = 70 Mbps**

The offered traffic is 84 Mbps, whereas the permitted traffic at the target utilisation is only 70 Mbps.

Since:

84 Mbps > 70 Mbps

**Therefore, a 100 Mbps Ethernet uplink is inadequate to satisfy the specified utilisation target.**

### 5. Calculate the Minimum Required Link Capacity

Minimum link capacity = Aggregate offered traffic / Target utilisation

= 84 / 0.70

**Minimum required link capacity = 120 Mbps**

### 6. Recommendation

The minimum required capacity is 120 Mbps. Therefore, a 100 Mbps uplink is insufficient.

A **1 Gbps Gigabit Ethernet uplink** is recommended because it provides sufficient bandwidth, additional headroom for traffic fluctuations and support for future laboratory expansion.

---

## ALTERNATIVE CONCEPT ANALYSIS

### Shared 100 Mbps Hub-Based Segment vs Switched Ethernet LAN

Suppose the university uses a shared 100 Mbps hub-based network segment instead of a switched Ethernet LAN.

### 1. Shared Bandwidth Calculation

Given:

- Total shared bandwidth = 100 Mbps
- Number of simultaneously active systems = 28

Assuming equal bandwidth sharing:

Bandwidth per system = Total bandwidth / Number of active systems

= 100 / 28

**Average available bandwidth per system = 3.57 Mbps**

This is an idealised average. Actual throughput may vary because of contention, collisions and protocol overhead.

### 2. Effect of Collision Domains and Shared Bandwidth

In a hub-based network, all connected devices share the same communication medium and collision domain.

- **Collision Domains:** All connected devices belong to one shared collision domain.
- **Shared Bandwidth:** The total 100 Mbps bandwidth is shared among active devices.
- **Simultaneous Transmissions:** When multiple devices transmit simultaneously, collisions and contention may occur.
- **CSMA/CD:** Traditional half-duplex Ethernet uses Carrier Sense Multiple Access with Collision Detection to manage collisions.
- **Performance:** As the number of active devices increases, contention increases and the available bandwidth per device decreases.

### 3. Comparison with Switched Full-Duplex Ethernet

| Criteria | Hub-Based Network | Switched Full-Duplex Ethernet |
|---|---|---|
| Bandwidth | Shared among connected devices. | Dedicated link capacity per switch port. |
| Collision Domains | All devices share one collision domain. | Each switch port forms a separate collision domain. |
| Simultaneous Transmission | Collisions and contention can occur in half-duplex operation. | Supports simultaneous transmission and reception without traditional Ethernet collisions. |
| Performance | Performance decreases as the number of active devices increases. | Provides better performance and more predictable communication. |
| Scalability | Limited scalability under heavy traffic. | Supports easier expansion and network management. |
| Reliability | A shared segment can affect communication for all connected devices. | Individual access-link failures generally affect only the connected device. |

### 4. Evaluation

The hub-based network provides only approximately 3.57 Mbps per active system under the idealised equal-sharing assumption. Actual throughput may be lower due to contention, collisions and protocol overhead.

In contrast, a switched full-duplex Ethernet network provides dedicated link capacity to each connected device and eliminates traditional shared-medium Ethernet collisions.

However, the aggregate traffic still travels through the uplink, so the uplink must be designed with sufficient capacity to avoid congestion.

**Final Recommendation:**

A switched full-duplex Ethernet LAN is recommended instead of a shared hub-based network because it provides better performance, higher reliability, easier fault isolation and improved scalability for the university campus.

---

## FINAL CONCLUSION

The university campus requires a reliable and scalable network infrastructure to support its 600 wired computers, 250 wireless devices, servers, printers and laboratory systems.

A combination of managed switches, routers, network interface cards, optical fibre and wireless access points provides an appropriate networking solution.

The campus should primarily use LAN infrastructure, with wired Ethernet for fixed laboratory devices and Wi-Fi for mobile users in libraries and hostels.

The laboratory bandwidth calculation shows that the offered traffic is 84 Mbps, requiring a minimum uplink capacity of 120 Mbps to maintain the specified 70% utilisation target. Therefore, a 1 Gbps switched Ethernet uplink is recommended.

A switched full-duplex Ethernet network is preferable to a shared hub-based network because it reduces collisions, provides dedicated link capacity and supports future network expansion.

**Overall, the recommended network design provides reliable communication, efficient bandwidth utilisation, better fault isolation and scalability for the university campus.**
