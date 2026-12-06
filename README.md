# Segmented Network Design for Staff and Guest Access

A **Cisco Packet Tracer** implementation of a segmented enterprise wireless and wired network that isolates internal **Staff Wi-Fi**, **Guest Wi-Fi**, and **Internal Servers** over shared physical infrastructure using **IEEE 802.1Q VLAN trunking**, **Router-on-a-Stick inter-VLAN routing**, stateful **DHCP**, and an **Extended IP Access Control List (`GUEST-ISOLATION`)**.

---

## Architecture Overview

Rather than deploying separate switches and routers for each user group, this architecture enforces least-privilege network segmentation across a single **Cisco 2960-24TT** switch (`Switch0`) and a **Cisco 2911** router (`Router1`):

- **VLAN 10 (`STAFF-WIFI`):** Trusted internal staff laptops connecting via `TC-STAFF` (WPA2-PSK AES, Channel 1).
- **VLAN 20 (`GUEST-WIFI`):** External visitor laptops connecting via `TC-GUEST` (WPA2-PSK AES, Channel 11).
- **VLAN 30 (`SERVERS`):** Dedicated server subnet hosting both the internal Staff File Server and the Public Test Server.

---

## Network Addressing & Wireless Plan

| Segment | VLAN ID & Name | SSID & Security | 2.4 GHz Channel | Subnet / Mask | Default Gateway | Host / DHCP Assignment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Staff Wi-Fi** | VLAN 10 (`STAFF-WIFI`) | `TC-STAFF` (WPA2-PSK AES) | Ch 1 | `192.168.10.0/24` | `192.168.10.1` (`Gig0/0.10`) | DHCP Pool `.10–.254` (`Laptop2`: `192.168.10.10`) |
| **Guest Wi-Fi** | VLAN 20 (`GUEST-WIFI`) | `TC-GUEST` (WPA2-PSK AES) | Ch 11 | `192.168.20.0/24` | `192.168.20.1` (`Gig0/0.20`) | DHCP Pool `.10–.254` (`Laptop1`: `192.168.20.10`) |
| **Server Farm** | VLAN 30 (`SERVERS`) | Wired (`Fa0/3` – `Fa0/4`) | N/A | `192.168.30.0/24` | `192.168.30.1` (`Gig0/0.30`) | `Server0` (Staff File Server): `192.168.30.10`<br>`Server1` (Public Test Server): `192.168.30.20` |

---

## Key Features Implemented

- **Layer 2 Isolation & 802.1Q Trunking (`Switch0`):** Access ports `Fa0/1`–`Fa0/4` are assigned to VLANs `10`, `20`, and `30` with `spanning-tree portfast` enabled, while `GigabitEthernet0/1` carries tagged traffic to `Router1`.
- **Interference-Free Wireless (`AccessPoint0`, `AccessPoint1`):** Dedicated SSIDs operating on non-overlapping 2.4 GHz channels (Channel 1 and Channel 11) with WPA2-PSK (AES) encryption.
- **Router-on-a-Stick & DHCP (`Router1`):** Subinterfaces `Gig0/0.10`, `Gig0/0.20`, and `Gig0/0.30` act as default gateways and serve isolated DHCP pools (`STAFF-POOL` and `GUEST-POOL`), reserving `.1`–`.9` for static infrastructure.
- **Inbound Extended ACL (`GUEST-ISOLATION`):** Applied inbound on `GigabitEthernet0/0.20` to enforce strict access control:
  ```ios
  ip access-list extended GUEST-ISOLATION
   deny ip 192.168.20.0 0.0.0.255 host 192.168.30.10
   deny ip 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255
   permit ip any any

  Repository Files
project7.pkt — Complete Cisco Packet Tracer simulation topology with pre-configured switch, router, access points, servers, and wireless clients.

Segmented_Network_guest_and_staff.pdf — Full technical project report including CLI configurations, topology diagrams, screenshots, and the 11-point verification test matrix.

How to Run
Open project7.pkt in Cisco Packet Tracer (v8.0 or newer).

Wait for all link lights to turn green (or click Fast Forward Time).

Open Desktop → Command Prompt or Web Browser on Laptop2 (Staff) and Laptop1 (Guest) to test ping and HTTP access (http://192.168.30.10 and http://192.168.30.20).

## Repository Files

- **[`project7.pkt`](project7.pkt)** — Complete Cisco Packet Tracer simulation topology with pre-configured switch, router, access points, servers, and wireless clients.
- **[`Segmented_Network_guest_and_staff.pdf`](Segmented_Network_guest_and_staff.pdf)** — Full technical project report including CLI configurations, topology diagrams, screenshots, and the 11-point verification test matrix.

> **How to Download the PDF Report & `.pkt` File:**  
> 1. Click **[`Segmented_Network_guest_and_staff.pdf`](Segmented_Network_guest_and_staff.pdf)** (or **[`project7.pkt`](project7.pkt)**) above.  
> 2. On the file page, click the **Download raw file** icon (`↓`) in the top-right toolbar (or click **Raw**) to save the file directly to your device.
