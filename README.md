# Enterprise Branch Network Lab (Cisco Packet Tracer)

A baseline enterprise branch office network built in **Cisco Packet Tracer** demonstrating core Network Administration skills: **VLSM subnetting**, **VLAN segmentation**, **Router-on-a-Stick (802.1Q)**, **DHCP**, **NAT/PAT**, **Access Control Lists (ACLs)**, and **secure remote management (SSHv2)**.

> **Current Status:** `Baseline_Working.pkt` completed and verified. Troubleshooting scenarios (`Troubleshooting_Lab.pkt`) will be added in the next update.

---

## Network Topology

![Network Topology](screenshots/topology_baseline.png)

### Devices Used
- **R1-EDGE** (`Cisco 2911`): Edge router handling Inter-VLAN routing, DHCP services, ACL enforcement, Default Routing, and NAT/PAT.
- **SW1-CORE** (`Cisco 2960-24TT`): Access/Distribution switch managing VLANs, 802.1Q trunking, and SSHv2 management.
- **ISP-ROUTER** (`Cisco 2911`): Simulated ISP router connecting the enterprise edge to the external network.
- **Srv WEB** (`Server-PT`): Internal web server (VLAN 40).
- **Internet** (`Server-PT`): Simulated external host (`8.8.8.8`) for WAN connectivity testing.
- **End Devices** (`PC-PT`): `PC ADMIN`, `PC STAFF`, and `PC GUEST`.

---

## IP Addressing & VLAN Plan (VLSM)

| VLAN ID | Name | Subnet / CIDR | Default Gateway | DHCP Range / Assignment | Purpose |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **10** | `ADMIN` | `192.168.10.0/28` | `192.168.10.1` | DHCP (`.1–.5` excluded; SW1 SVI: `.2`) | IT Administration |
| **20** | `STAFF` | `192.168.20.0/24` | `192.168.20.1` | DHCP (`.1–.10` excluded) | Office Employees |
| **30** | `GUEST` | `192.168.30.0/24` | `192.168.30.1` | DHCP (`.1–.10` excluded) | Guest Network (Isolated) |
| **40** | `SERVERS` | `192.168.40.0/28` | `192.168.40.1` | Static (`Srv WEB`: `192.168.40.10`) | Internal Servers |

### WAN / ISP Addressing

| Device | Interface | IP Address | Subnet Mask | Role |
| :--- | :--- | :--- | :--- | :--- |
| **R1-EDGE** | `G0/1` | `203.0.113.2` | `255.255.255.252` | WAN Interface (`ip nat outside`) |
| **ISP-ROUTER** | `G0/0` | `203.0.113.1` | `255.255.255.252` | ISP Link to R1-EDGE |
| **ISP-ROUTER** | `G0/1` | `8.8.8.1` | `255.255.255.0` | Gateway for Simulated Internet |
| **Internet** | `Fa0` | `8.8.8.8` | `255.255.255.0` | External Test Server |

---

## Key Features Configured

1. **VLANs & Trunking (`SW1-CORE`)**
   - Assigned access ports (`Fa0/1`–`Fa0/4`) to VLANs `10`, `20`, `30`, and `40` with `spanning-tree portfast` enabled.
   - Configured `GigabitEthernet0/1` as an 802.1Q trunk carrying only allowed VLANs (`10,20,30,40`).
2. **Router-on-a-Stick & DHCP (`R1-EDGE`)**
   - Created sub-interfaces (`G0/0.10` to `G0/0.40`) using `encapsulation dot1Q`.
   - Configured DHCP pools (`ADMIN_POOL`, `STAFF_POOL`, `GUEST_POOL`) with reserved IP exclusions.
3. **Network Security (ACL)**
   - Applied Extended ACL **`BLOCK_GUEST`** inbound on `G0/0.30` to prevent the `GUEST` VLAN from accessing `ADMIN`, `STAFF`, or `SERVERS`, while permitting Internet access.
4. **WAN & NAT/PAT (`R1-EDGE`)**
   - Configured a static default route (`0.0.0.0/0`) pointing to `ISP-ROUTER` (`203.0.113.1`).
   - Enabled **NAT/PAT (Overload)** via Standard ACL **`NAT_TRAFFIC`** to translate internal subnets to the public WAN IP (`203.0.113.2`).
5. **Secure Remote Management (SSHv2)**
   - Configured **SSHv2** with RSA 1024-bit keys and local authentication on both `SW1-CORE` (`192.168.10.2`) and `R1-EDGE` (`192.168.10.1`).
   - Disabled unencrypted Telnet (`transport input ssh`) and restricted VTY access strictly to VLAN 10 (`ADMIN_SSH`).

---

## Verification Results

- **DHCP Assignment:** All client PCs successfully lease IP addresses within their respective VLAN subnets.
- **Internal & External Reachability:**
  - `PC ADMIN` & `PC STAFF` → `Srv WEB` (`192.168.40.10`): **Success**
  - `PC ADMIN` & `PC STAFF` → `Internet` (`8.8.8.8`): **Success**
  - `PC GUEST` → `Internet` (`8.8.8.8`): **Success**
  - `PC GUEST` → `Srv WEB` (`192.168.40.10`): **Blocked** (`Destination host unreachable`)
- **NAT Translation:** Verified active dynamic translations to `203.0.113.2` using `show ip nat translations` on `R1-EDGE`.
- **SSH Access Control:**
  - `PC ADMIN` (VLAN 10) → SSH to `192.168.10.1` & `192.168.10.2`: **Allowed**
  - `PC STAFF` (VLAN 20) → SSH/Telnet to `192.168.10.1` & `192.168.10.2`: **Refused**

---

## Repository Structure

```text
├── packet-tracer-files/
│   └── Baseline_Working.pkt          # Clean, verified baseline topology
├── configs/
│   ├── SW1-CORE_running_config.txt   # Switch running configuration
│   ├── R1-EDGE_running_config.txt    # Edge router running configuration
│   └── ISP-ROUTER_running_config.txt # ISP router running configuration
├── screenshots/
│   └── topology_baseline.png         # Network topology diagram
└── README.md