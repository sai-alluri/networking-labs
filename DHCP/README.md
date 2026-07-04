# 📡 DHCP Configuration Lab (Using DHCP Server)

## 🎯 Objective

Configure a DHCP Server to automatically assign IP addresses to client PCs connected through a switch.

---

## 🛠️ Tools Used

- Cisco Packet Tracer

---

## 🖥️ Devices Used

| Device | Quantity |
|---------|---------:|
| DHCP Server | 1 |
| Switch 2960 | 1 |
| PC | 3 |

---

## 🌐 Network Topology

```
          DHCP Server
               |
           +--------+
           | Switch |
      _____|___|_____
     |      |       |
    PC1    PC2     PC3
```

---

## 📖 Concepts Covered

- DHCP (Dynamic Host Configuration Protocol)
- DORA Process
- Automatic IP Address Assignment
- Default Gateway
- Subnet Mask

---

## ⚙️ Configuration Steps

### Step 1: Add Devices

- 1 DHCP Server
- 1 Switch
- 3 PCs

### Step 2: Connect Devices

Use **Copper Straight-Through Cable**.

- Server → Switch
- PC1 → Switch
- PC2 → Switch
- PC3 → Switch

### Step 3: Configure Server

Desktop → IP Configuration

| Field | Value |
|-------|-------|
| IP Address | 192.168.1.1 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 192.168.1.1 |

### Step 4: Configure DHCP Service

Services → DHCP → ON

| Field | Value |
|-------|-------|
| Pool Name | LAN |
| Default Gateway | 192.168.1.1 |
| Start IP | 192.168.1.2 |
| Subnet Mask | 255.255.255.0 |
| Maximum Users | 50 |

Click **Add**.

### Step 5: Configure PCs

Desktop → IP Configuration → DHCP

The PCs receive IP addresses automatically.

Example:

| Device | IP Address |
|---------|------------|
| PC1 | 192.168.1.2 |
| PC2 | 192.168.1.3 |
| PC3 | 192.168.1.4 |

---

## 🔄 DHCP DORA Process

```
Discover
   ↓
Offer
   ↓
Request
   ↓
Acknowledgement
```

---

## ✅ Verification

- All PCs received IP addresses automatically.
- Devices can communicate successfully.

Example:

```
ping 192.168.1.3
```

Expected Output:

```
Reply from 192.168.1.3
```

---

## 📚 Learning Outcome

- Learned DHCP configuration.
- Understood the DORA Process.
- Configured a DHCP Server.
- Verified automatic IP assignment.

---

## 📷 Screenshots

- Network Topology
- Server IP Configuration
- DHCP Service Configuration
- PC IP Configuration
- Ping Test

---

## 👨‍💻 Author

**Sai Alluri**

B.Tech | Networking & Cybersecurity Enthusiast
