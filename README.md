# Active Directory Home Lab (`ad.corp.lab`)

A hands-on enterprise Active Directory lab built with **Windows Server 2025** on **Oracle VirtualBox**, documenting core identity, DNS, DHCP, and network segmentation fundamentals.
```
 Project Status: In Progress — Core AD DS & DNS complete; DHCP, OUs, and client onboarding next.
```
---

## Architecture & Environment

| Component | Details |
| :--- | :--- |
| **Hypervisor** | Oracle VirtualBox |
| **Domain Controller** | `DC-01` (Windows Server 2025) |
| **Domain / Forest** | `ad.corp.lab` |
| **Network Mode** | Isolated lab (offline — no external internet access yet) |
| **Subnet** | `192.168.10.0/24` |
| **DC Static IP** | `192.168.10.10` |
| **Default Gateway / Current Forwarder** | `192.168.10.1` |

---

## Completed Milestones

### 1. Virtual Machine & Base Configuration
- Deployed **Windows Server 2025** (`DC-01`) inside Oracle VirtualBox.
- Configured a static IPv4 address (`192.168.10.10/24`) on the server interface.
- Kept the lab intentionally isolated (offline) while building out core Active Directory services.

### 2. Active Directory Domain Services (AD DS)
- Installed the **AD DS** server role.
- Promoted `DC-01` to a Domain Controller, creating the new forest and domain **`ad.corp.lab`**.
<img width="509" height="443" alt="Screenshot 2026-12-18 153758" src="https://github.com/user-attachments/assets/5d568b11-8d44-4466-b212-ce60f0d3f0ee" />
<img width="514" height="448" alt="Screenshot 2026-12-18 153538" src="https://github.com/user-attachments/assets/fd517940-0ba5-4d70-9345-3d9a68283c55" />
<img width="510" height="443" alt="Screenshot 2026-12-18 153352" src="https://github.com/user-attachments/assets/f5237957-bc2f-4756-9a8c-77cc3e2e5afc" />

### 3. DNS Configuration
- Verified auto-created **Forward Lookup Zones**:
  - `ad.corp.lab`
  - `_msdcs.ad.corp.lab`
- Created the **IPv4 Reverse Lookup Zone**:
  - **Zone Name:** `10.168.192.in-addr.arpa`
  - **Type:** Active Directory-Integrated Primary
  - **Status:** Running
- **DNS Forwarders Note:** `192.168.10.1` currently displays `<Unable to resolve>` because `DC-01` is intentionally offline. Internal domain resolution operates independently; external forwarders (`8.8.8.8` / `1.1.1.1`) will be configured once internet access is added.

---

## Verification Steps

```powershell
# Verify forward lookup
nslookup dc-01.ad.corp.lab

# Verify reverse lookup
nslookup 192.168.10.10

```
### 4. DHCP Server Configuration
- Disabled VirtualBox's built-in DHCP server for the lab network to prevent rogue leases and ensure clients pull DNS from `DC-01`.
- Installed the **DHCP Server** role on `DC-01` and completed post-deployment authorization in Active Directory.
- Created and activated the **`Lab Clients`** IPv4 scope:

| Scope Setting | Configured Value |
| :--- | :--- |
| **Scope Name** | `Lab Clients` |
| **Address Pool** | `192.168.10.100` – `192.168.10.200` |
| **Subnet Mask** | `255.255.255.0` (`/24`) |
| **Lease Duration** | 8 days (default) |
| **Router (Option 003)** | `192.168.10.1` |
| **Parent Domain (Option 015)** | `ad.corp.lab` |
| **DNS Server (Option 006)** | `192.168.10.10` |
| **State** | Active |

## Verification Steps
```
# Verify forward and reverse DNS lookup
nslookup -type=A dc-01.ad.corp.lab
nslookup 192.168.10.10

# Verify active DHCP scope
Get-DhcpServerv4Scope
```
---


## Planned Organizational Unit (OU) Structure

To keep administration clean and mirror a realistic enterprise layout, `ad.corp.lab` will use the following tiered OU hierarchy:

```text
ad.corp.lab
├── _Admins              # Tiered admin accounts (separate from daily-driver users)
├── _ServiceAccounts     # Non-interactive service and application accounts
├── Departments
│   ├── IT
│   ├── HR
│   ├── Finance
│   └── Sales
├── Workstations         # Domain-joined Windows 10/11 client computers
├── Servers              # Member servers (file servers, app servers, etc.)
└── Disabled_Objects     # Offboarded users and decommissioned devices
```
