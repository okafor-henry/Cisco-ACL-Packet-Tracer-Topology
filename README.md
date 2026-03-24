# Cisco-ACL-Packet-Tracer-Topology
This repository contains a complete Cisco Packet Tracer project demonstrating the use of **Access Control Lists (ACLs)** to filter and secure network traffic. The topology is designed to help learners understand how Standard and Extended ACLs work in real networks.
## project Overview
Cisco access control lists (ACLs) are sequential collections of permit and deny statement used though a router or switch interface
*     This project overviews:
- Inter-VLAN routing with ACL filtering
- Standard ACL (source-based Filtering)
- Extended ACL (source + destination + protocol filtering)
- interface-level inbound/outbound ACL application
- Traffic restriction between department (e.g , Admin, HR, Guest)
  # Primary purpose of ACL
  The purpose of a access contorl list (ACL) is to act as a packet filter for your network.it allow you to decide exaclty what traffic is allowed to pass through a router or switch interface and what should be blocked
  ## Network Topology
  **Devices:**
  - 1 * Router (R1)
  - 2 * Switches (SW1)
  - 3 * VLANs (Admin, HR, Guest)
  - VLAN 10(1PCs) VLAN 20(1PCs) VLAN 30(1PCS & 1SERVER)
    <img width="1920" height="1008" alt="Screenshot 2026-03-24 202343" src="https://github.com/user-attachments/assets/269cff5d-2479-4963-b77f-3a1beb069fa9" />
**IP scheme Example:**
*      | VLAN | Network | Gateway |
*     | Admin | 192.168.20.0/24 | 192.168.20.1 |
*      | HR |  192.168.30.0/24 |  192.168.30.1 |
*          | Guest | 192.168.10.0/24 | 192.168.10.1 |
## ACL Requirement Implemented
### Standard ACL 
*      Block Guest VLAN from accessing Admin VLAN
  <img width="960" height="1008" alt="Screenshot 2026-03-23 110720" src="https://github.com/user-attachments/assets/28dbbc13-a0fe-4634-86e4-28eb627ca808" />
! Standard ACL to block host 192.168.10.0
## Extended ACL
Allow only HTTP traffic fron 192.168.20.0/24 to 192.168.30.0/24
<img width="960" height="1008" alt="Screenshot 2026-03-23 113744" src="https://github.com/user-attachments/assets/33f86552-ab5a-4168-8ee5-c63011b7e3e5" />
### Conclusion
This project demonstrates the critiacl role of access control list (ACLs) as a fundational tool for network security. By implementing both *Standard and Extended* ALs, we have shown how to effectively filter traffic based on source, destination, and specific protocol. The project highlight that while ACLs are a powerful first line of defense, their effectiveness depends heavily on precise rule ordering and a thorough understanding of the [cisco access-control.zip](https://github.com/user-attachments/files/26226611/cisco.access-control.zip)
