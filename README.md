Switching and Spanning Tree Protocol (STP) Lab
Cisco Packet Tracer | Computer Networking Coursework | University of Cincinnati  
Student: Sean Hughes
Project Overview
This lab explores how Spanning Tree Protocol (STP) prevents Layer 2 switching loops when multiple switches are connected through redundant links. The assignment called for a local area network of four interconnected switches in Cisco Packet Tracer, using PT-Switch (six interfaces) or Cisco 2950-24 (24 interfaces) switches and Copper Cross-Over cables between switches.
STP can place a redundant port in a non-forwarding state so that duplicate paths do not create switching loops while the physical connections remain available.
Objectives
Create a local area network with four interconnected switches.
Select appropriate switch models and switch-to-switch cabling.
Understand why redundant Ethernet paths can cause Layer 2 loops.
Observe how STP prevents loops by controlling port forwarding.
Develop confidence with Packet Tracer topology construction and troubleshooting.
Tools and Technologies
Simulator: Cisco Packet Tracer
Device options specified by the assignment: PT-Switch or Switch 2950-24
Connections: Copper Cross-Over cables
Networking concept: Spanning Tree Protocol (STP), Layer 2 switching
Lab Process
The following describes the assigned workflow and the cabling question I worked through. It does not claim verification results that have not been documented.
Reviewed the assignment requirements. The topology needed four interconnected switches and redundant links so STP behavior could be investigated.
Selected switch devices. The project specified PT-Switch (six interfaces) or Switch 2950-24 (24 interfaces).
Worked through the cable selection. I specifically needed to determine which connection type to use for the wires between switches. The assignment specified Copper Cross-Over cables for these switch-to-switch connections.
Connected the switches. Switch ports were to be linked to create the required LAN topology with redundant paths.
Examined STP behavior. The lab's purpose was to see how STP automatically prevents switching loops by blocking one or more redundant ports.
Documented observations. The Packet Tracer file and screenshots can be added to show the actual topology and port behavior once available.
Technical Explanation
A network with multiple paths between Layer 2 switches can form a loop. Without a loop-prevention protocol, broadcast frames may circulate repeatedly. STP identifies a loop-free forwarding topology by electing a root bridge and selecting forwarding and non-forwarding paths. This permits redundant physical connections without allowing an active forwarding loop.
For switches that support the relevant Cisco IOS commands, useful verification commands include:
```text
show spanning-tree
show interfaces status
```
These commands are suggested verification steps, not commands I can confirm were executed during this lab. Available commands vary by Packet Tracer switch model.
Troubleshooting and Learning
Question encountered: Which connection type should I use for the wires linking the switches in Packet Tracer?
Resolution from the assignment: Use Copper Cross-Over cables to connect the switches. This reinforced the importance of reading device and cable requirements before building a topology.
Main takeaway: Redundant switch links can improve resilience, but Layer 2 loops need to be prevented. STP manages which paths are allowed to forward traffic.
Evidence and Files
Add these materials when available:
The original `.pkt` Packet Tracer project
A screenshot of the four-switch topology
Screenshots showing relevant STP port states or command output, if captured
Notes on any additional testing or troubleshooting actually completed
> **Documentation note:** The exact port numbers, root bridge, blocked ports, and final connectivity results are not recorded here because the original Packet Tracer file has not been provided. They should be added only after checking the project.
Skills Demonstrated
Basic network topology design
Switch-to-switch cabling in Packet Tracer
Understanding of Layer 2 redundancy and loop prevention
Interpreting lab requirements and correcting setup uncertainty
Technical documentation
References
Cisco: Spanning Tree Protocol overview and configuration resources
Cisco Packet Tracer
---
Created as part of my Information Technology coursework at the University of Cincinnati.
