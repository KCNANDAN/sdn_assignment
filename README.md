# 🔗 Link Failure Detection and Recovery using Mininet and Open vSwitch

> **Subject Code:** UE24CS252B | **Subject Name:** Computer Networks
> **Submitted By:** K C Nandan | **SRN:** PES2UG24AM072

---

## 📋 Table of Contents

1. [Problem Statement](#1-problem-statement)
2. [SDN Architecture](#2-sdn-architecture)
3. [Mininet Topology Design](#3-mininet-topology-design)
4. [Controller Implementation](#4-controller-implementation)
5. [Flow Rule Management](#5-flow-rule-management)
6. [Functionality Implementation](#6-functionality-implementation)
7. [Performance Evaluation](#7-performance-evaluation)
8. [Python Script](#8-python-script)
9. [Screenshots of Demo](#9-screenshots-of-demo)
10. [Conclusion](#10-conclusion)

---

## 1. Problem Statement

Traditional networks may lose communication when a physical or logical link fails. The objective of this project is to **simulate link failure in a Software Defined Networking (SDN) environment** using Mininet and observe disconnection and recovery behavior.

---

## 2. SDN Architecture

The project follows the standard three-layer SDN architecture:

| Layer | Role |
|---|---|
| **Application Layer** | Defines policies and monitoring |
| **Control Layer** | Controller decides forwarding behavior |
| **Infrastructure Layer** | Switches and hosts forward traffic |

![SDN Architecture](images/sdn_architecture.svg)

**Components used in this project:**
- `h1`, `h2` → Hosts
- `s1`, `s2`, `s3` → Open vSwitch switches
- `c0` → Controller instance

---

## 3. Mininet Topology Design

![Topology Flowchart](images/topology_flowchart.svg)

```
h1 ---- s1 ---- s2 ---- h2
         |
        s3
```

| Component | Count |
|---|---|
| Hosts | 2 (h1, h2) |
| Switches | 3 (s1, s2, s3) |
| Controller | 1 (c0) |

---

## 4. Controller Implementation

The **Mininet default OpenFlow-compatible controller** (`c0`) was used. Responsibilities:

- Manages switch connectivity
- Makes packet forwarding decisions
- Installs forwarding entries into switches via OpenFlow protocol

---

## 5. Flow Rule Management

Flow entries were verified using `ovs-ofctl`:

```bash
sudo ovs-ofctl dump-flows s1
sudo ovs-ofctl dump-flows s2
sudo ovs-ofctl dump-flows s3
```

**Observed rules include:** ARP, ICMP, and packet counter entries.

---

## 6. Functionality Implementation

Three scenarios were tested:

| Scenario | Command | Result |
|---|---|---|
| **Normal Connectivity** | `pingall` | ✅ 0% packet loss |
| **Link Failure** | `link s1 s2 down` → `pingall` | ❌ 100% packet loss |
| **Recovery** | `link s1 s2 up` → `pingall` | ✅ 0% packet loss |

---

## 7. Performance Evaluation

Throughput was measured using `iperf`:

```bash
mininet> h2 iperf -s &
mininet> h1 iperf -c h2
```

| Metric | Value |
|---|---|
| **Bandwidth** | ~22.8 Gbits/sec |
| **Transfer** | 26.5 GBytes over 10 seconds |
| **Packet Loss (Normal)** | 0% |
| **Packet Loss (Failure)** | 100% |

---

## 8. Python Script

```python
from mininet.topo import Topo

class MyTopo(Topo):
    def build(self):
        h1 = self.addHost('h1')
        h2 = self.addHost('h2')
        s1 = self.addSwitch('s1')
        s2 = self.addSwitch('s2')
        s3 = self.addSwitch('s3')
        self.addLink(h1, s1)
        self.addLink(s1, s2)
        self.addLink(s2, h2)
        self.addLink(s1, s3)

topos = {'mytopo': (lambda: MyTopo())}
```

Full script available in [`topology.py`](topology.py).

### ▶️ How to Run

```bash
# Run with custom topology
sudo mn --custom topology.py --topo mytopo

# Inside Mininet CLI
mininet> pingall                  # Test connectivity
mininet> link s1 s2 down          # Simulate link failure
mininet> pingall                  # Verify failure
mininet> link s1 s2 up            # Recover link
mininet> pingall                  # Verify recovery

# Throughput test
mininet> h2 iperf -s &
mininet> h1 iperf -c h2
```

---

## 9. Screenshots of Demo

> Screenshots demonstrate the three scenarios: normal connectivity, link failure, and recovery.

*(Add your demo screenshots to the `images/` folder and reference them here.)*

---

## 10. Conclusion

This project successfully demonstrated **link failure detection and recovery** in an SDN environment using Mininet and Open vSwitch. Flow rules, throughput, and network behavior were verified under normal, failure, and recovery conditions, validating the core principles of SDN-based network management.

---

*UE24CS252B — Computer Networks | PES University*