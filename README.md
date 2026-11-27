# Enterprise Network Security Architecture

> Design, implementation and security evaluation of a segmented enterprise network using Cisco Packet Tracer.

**Cisco IOS | VLANs | OSPF | BGP | Extended ACLs | SSH | Network Security**

---

## Project Overview

This project investigates how enterprise network segmentation and explicit access control policies can reduce unnecessary internal connectivity while preserving legitimate business communication.

Two enterprise network architectures were independently designed, implemented and evaluated within Cisco Packet Tracer:

- **Network 1:** A flat enterprise network establishing a baseline for internal connectivity.
- **Network 2:** A segmented enterprise architecture incorporating departmental VLANs, dynamic routing, extended ACLs, dedicated management infrastructure, branch connectivity and a demilitarised zone (DMZ).

The project demonstrates practical network infrastructure engineering, security architecture, infrastructure configuration, troubleshooting and technical validation.

## Key Achievements

| Metric | Result |
|---|---:|
| Enterprise network implementations | 2 |
| VLANs and dedicated subnets | 11 |
| Dynamic routing protocols | OSPF and BGP |
| Recorded segmented-network connectivity tests | 17 |
| Expected test outcomes matched | 17/17 |
| Recorded test success rate | 100% |
| Technical project documentation | 22 pages |
| Project status | Completed |

---

## Project Objectives

- Design and implement a functional enterprise network.
- Compare flat and segmented network architectures.
- Establish logical network boundaries using VLANs.
- Configure Layer 2 and Layer 3 network infrastructure.
- Implement internal and external dynamic routing.
- Enforce least-privilege network access using extended ACLs.
- Restrict unnecessary interdepartmental connectivity.
- Preserve authorised access to shared enterprise services.
- Reduce potential opportunities for lateral movement.
- Validate network behaviour through repeatable connectivity testing.

---

## Technologies and Protocols

| Technology | Application |
|---|---|
| Cisco Packet Tracer | Network simulation and implementation |
| Cisco IOS | Router and switch configuration |
| IPv4 | Network addressing and subnetting |
| VLANs | Logical network segmentation |
| IEEE 802.1Q | VLAN trunking |
| SVIs | VLAN gateways and inter-VLAN routing |
| OSPF | Internal dynamic routing |
| BGP | External routing to a simulated ISP |
| Extended ACLs | Network traffic filtering and access control |
| SSH | Secure remote infrastructure management |
| ICMP | Connectivity testing and troubleshooting |
| DMZ | Separation of public-facing infrastructure |

---

## Network Architecture

### Network 1 — Flat Baseline Architecture

The baseline network represents an enterprise environment in which internal departments share a common subnet with limited internal access restrictions.

The following diagram provides a simplified logical representation of the baseline network.

```mermaid
flowchart TD
    EXT["External Test Server<br/>198.51.100.10"]
    ISP["Simulated ISP Router"]
    EDGE["Enterprise Edge Router"]
    SW["Internal Switching Infrastructure"]

    EXT --- ISP
    ISP ---|"BGP"| EDGE
    EDGE --- SW

    subgraph FLAT["Shared Internal Network — 192.168.10.0/24"]
        direction TB

        SW --- HR["HR Workstations"]
        SW --- FIN["Finance Workstations"]
        SW --- SALES["Sales Workstations"]
        SW --- IT["IT Workstations"]
        SW --- SRV["Internal Servers"]
    end

    classDef external fill:#334155,stroke:#64748b,color:#ffffff
    classDef router fill:#1d4ed8,stroke:#60a5fa,color:#ffffff
    classDef endpoint fill:#92400e,stroke:#f59e0b,color:#ffffff

    class EXT,ISP external
    class EDGE,SW router
    class HR,FIN,SALES,IT,SRV endpoint
```

### Baseline Security Characteristics

- Departments share the `192.168.10.0/24` internal subnet.
- Internal endpoints have broad network-level reachability.
- HR workstations can communicate with Finance workstations and servers.
- An ordinary internal workstation can reach the edge router for SSH administration.
- Limited logical separation exists between organisational functions.
- Unnecessary internal connectivity increases potential opportunities for lateral movement.

The baseline provides a comparison point for evaluating the security improvements introduced in Network 2.

---

### Network 2 — Segmented Enterprise Architecture

The segmented network introduces dedicated network boundaries, hierarchical infrastructure, dynamic routing and explicit traffic restrictions.

```mermaid
flowchart TD
    EXT["External Test Server<br/>198.51.100.10"]
    ISP["Simulated ISP"]
    EDGE["Enterprise Edge Router"]
    CORE["Layer 3 Core Switch<br/>SVIs and ACL Enforcement"]
    BR["Branch Routing Infrastructure"]

    EXT --- ISP
    ISP ---|"BGP"| EDGE
    EDGE ---|"OSPF"| CORE

    subgraph CAMPUS["Enterprise Campus"]
        direction TB

        HR["HR<br/>VLAN 10"]
        FIN["Finance<br/>VLAN 20"]
        SALES["Sales<br/>VLAN 30"]
        IT["IT and Administration<br/>VLAN 40"]

        CORE --- HR
        CORE --- FIN
        CORE --- SALES
        CORE --- IT
    end

    subgraph SERVICES["Enterprise Services"]
        direction TB

        SRV["Internal Servers<br/>VLAN 50"]
        SOC["Security Operations<br/>VLAN 70"]
        MGMT["Network Management<br/>VLAN 99"]

        CORE --- SRV
        CORE --- SOC
        CORE --- MGMT
    end

    subgraph ZONES["Separate Security Zones"]
        direction TB

        GUEST["Guest Network<br/>VLAN 60"]
        DMZ["Public-Facing DMZ<br/>VLAN 80"]

        CORE --- GUEST
        CORE --- DMZ
    end

    CORE ---|"Internal OSPF Routing"| BR

    subgraph BRANCH["Branch Office"]
        direction TB

        BU["Branch Users<br/>VLAN 110"]
        BA["Branch Administration<br/>VLAN 120"]

        BR --- BU
        BR --- BA
    end

    classDef external fill:#334155,stroke:#94a3b8,color:#ffffff
    classDef routing fill:#1d4ed8,stroke:#60a5fa,color:#ffffff
    classDef department fill:#0e7490,stroke:#22d3ee,color:#ffffff
    classDef service fill:#166534,stroke:#4ade80,color:#ffffff
    classDef security fill:#9a3412,stroke:#fb923c,color:#ffffff
    classDef branch fill:#6d28d9,stroke:#a78bfa,color:#ffffff

    class EXT,ISP external
    class EDGE,CORE,BR routing
    class HR,FIN,SALES,IT department
    class SRV,SOC,MGMT service
    class GUEST,DMZ security
    class BU,BA branch
```

The diagram abstracts individual access switches and physical connections to highlight the logical network architecture.

### Segmented Architecture Characteristics

- Dedicated departmental VLANs and IPv4 subnets.
- Layer 3 switching and inter-VLAN routing.
- Internal OSPF routing.
- External BGP routing.
- Extended ACL-based access policies.
- Dedicated infrastructure management network.
- Separate guest and DMZ networks.
- Branch office connectivity and segmentation.
- Selective access to internal enterprise services.

---

## Architecture Comparison

| Feature | Network 1 — Flat | Network 2 — Segmented |
|---|---|---|
| Internal addressing | Shared subnet | Dedicated subnets |
| VLAN architecture | Common internal VLAN | 11 VLANs |
| Internal access | Broad reachability | Policy-controlled |
| Internal routing | Limited | OSPF |
| External routing | BGP | BGP |
| Access control | Limited internal restrictions | Extended ACLs |
| Management access | Broad internal reachability | Dedicated management VLAN |
| Guest isolation | No dedicated guest zone | Dedicated guest VLAN |
| DMZ | No dedicated DMZ | Separate DMZ |
| Branch infrastructure | Not implemented | Segmented branch office |
| Security approach | Limited internal separation | Least-privilege connectivity |

---

## VLAN and IP Addressing Plan

| VLAN ID | Network Function | IPv4 Subnet |
|---:|---|---|
| 10 | Human Resources | `10.10.10.0/24` |
| 20 | Finance | `10.10.20.0/24` |
| 30 | Sales | `10.10.30.0/24` |
| 40 | IT and Administration | `10.10.40.0/24` |
| 50 | Internal Servers | `10.10.50.0/24` |
| 60 | Guest Network | `10.10.60.0/24` |
| 70 | Security Operations Centre | `10.10.70.0/24` |
| 80 | Demilitarised Zone | `10.10.80.0/24` |
| 99 | Network Management | `10.10.99.0/24` |
| 110 | Branch Users | `10.20.10.0/24` |
| 120 | Branch Administration | `10.20.20.0/24` |

### Additional Addressing

| Network | Address |
|---|---|
| Flat baseline network | `192.168.10.0/24` |
| Simulated external server | `198.51.100.10` |

All internal networks use private IPv4 addressing. The simulated external server uses an IPv4 address reserved for documentation purposes.

---

## Technical Implementation

### 1. Layer 2 Switching and VLAN Segmentation

Departmental endpoints were assigned to dedicated VLANs according to their organisational function.

Access ports connect individual endpoints, while IEEE 802.1Q trunk links transport multiple VLANs between switching infrastructure devices.

This establishes separate Layer 2 broadcast domains and provides the foundation for network segmentation and policy enforcement.

### 2. Layer 3 Switching and Inter-VLAN Routing

Switch virtual interfaces (SVIs) were configured on the Layer 3 core switch to provide default gateways for campus VLANs.

Inter-VLAN routing enables communication between logical networks where permitted by the configured access policies.

This allows the enterprise to maintain operational connectivity while enforcing network boundaries.

### 3. Dynamic Routing

#### Open Shortest Path First (OSPF)

OSPF was implemented internally to exchange routing information between enterprise infrastructure devices.

This provides dynamic route distribution across the enterprise and branch infrastructure.

#### Border Gateway Protocol (BGP)

BGP was implemented between the enterprise edge router and a simulated internet service provider.

This establishes external routing connectivity and provides a simulated representation of enterprise-to-provider network communication.

### 4. Extended Access Control Lists

Extended ACLs were implemented to restrict unnecessary communication between departments and security zones.

Access policies were designed to preserve legitimate business connectivity while restricting selected sensitive destinations.

The implementation involved:

- Identifying source and destination networks.
- Defining permitted and denied communication.
- Applying ACLs to appropriate interfaces.
- Selecting appropriate traffic directions.
- Maintaining correct ACL rule ordering.
- Validating policy enforcement through connectivity testing.

### 5. Secure Network Management

A dedicated management VLAN was implemented to separate infrastructure management interfaces from ordinary departmental traffic.

SSH was used for encrypted remote administration.

The management access policy was designed to restrict administrative connectivity to authorised IT workstations.

### 6. DMZ and Branch Infrastructure

A dedicated DMZ separates public-facing services from internal enterprise resources.

Branch infrastructure was incorporated into the internal routing architecture, with separate user and administrative networks and corresponding access restrictions.

---

## Access Control Architecture

### Selective Traffic Enforcement

The following diagram illustrates the recorded HR connectivity outcomes in the segmented network.

```mermaid
flowchart LR
    HR["HR Workstation<br/>10.10.10.21"]
    ACL["Layer 3 Gateway<br/>Extended ACL Policy"]

    FINPC["Finance Workstation<br/>10.10.20.21"]
    FINSRV["Finance Server<br/>10.10.50.101"]
    FILE["Shared File Server<br/>10.10.50.102"]

    HR --> ACL

    ACL -->|"DENY"| FINPC
    ACL -->|"DENY"| FINSRV
    ACL -->|"PERMIT"| FILE

    classDef source fill:#1d4ed8,stroke:#60a5fa,color:#ffffff
    classDef policy fill:#6d28d9,stroke:#a78bfa,color:#ffffff
    classDef blocked fill:#991b1b,stroke:#f87171,color:#ffffff
    classDef allowed fill:#166534,stroke:#4ade80,color:#ffffff

    class HR source
    class ACL policy
    class FINPC,FINSRV blocked
    class FILE allowed

    linkStyle 1,2 stroke:#ef4444,stroke-width:3px
    linkStyle 3 stroke:#22c55e,stroke-width:3px
```

This demonstrates that the segmented architecture does not simply block all communication. Instead, it restricts selected sensitive destinations while maintaining approved network paths.

### Access Policy Summary

| Source | Destination | Policy |
|---|---|---|
| HR | Finance resources | Deny |
| HR | Shared file server | Permit |
| Sales | Finance network | Deny |
| Sales | Management network | Deny |
| Sales | Shared file server | Permit |
| Guest | Selected internal networks | Deny |
| Guest | External server | Permit |
| Branch users | Branch administration | Deny |
| Branch users | Finance network | Deny |
| Branch users | Shared file server | Permit |
| DMZ web server | Selected branch user | Deny |
| DMZ web server | External server | Permit |
| Finance | Finance server | Permit |
| SOC | Log server | Permit |

These policies demonstrate the application of least-privilege principles at the network layer.

---

## Testing and Validation

The evaluation compares expected access policy decisions against observed Cisco Packet Tracer connectivity results.

Both permitted and denied traffic were tested to distinguish successful policy enforcement from general network connectivity failures.

### Validation Workflow

```mermaid
flowchart TD
    START["Define Expected Access Policy"]
    CONFIG["Configure VLANs, Routing and ACLs"]
    TEST["Execute Connectivity Test"]
    OBSERVE["Record Observed Outcome"]
    CHECK{"Does the observed outcome<br/>match the expected policy?"}

    PASS["Test Passed<br/>Record Evidence"]
    FAIL["Investigate Configuration"]
    FIX["Review Routing, VLANs and ACLs"]
    REPORT["Document Results and Limitations"]

    START --> CONFIG
    CONFIG --> TEST
    TEST --> OBSERVE
    OBSERVE --> CHECK

    CHECK -->|"Yes"| PASS
    CHECK -->|"No"| FAIL
    FAIL --> FIX
    FIX --> TEST

    PASS --> REPORT

    classDef process fill:#1d4ed8,stroke:#60a5fa,color:#ffffff
    classDef decision fill:#92400e,stroke:#fbbf24,color:#ffffff
    classDef success fill:#166534,stroke:#4ade80,color:#ffffff
    classDef failure fill:#991b1b,stroke:#f87171,color:#ffffff

    class START,CONFIG,TEST,OBSERVE,REPORT process
    class CHECK decision
    class PASS success
    class FAIL,FIX failure
```

### Recorded Test Results

| Metric | Result |
|---|---:|
| Total segmented-network connectivity checks | 17 |
| Expected allowed outcomes matched | 8/8 |
| Expected blocked outcomes matched | 9/9 |
| Total matched outcomes | 17/17 |
| Recorded test success rate | 100% |

### Detailed Connectivity Results

| Source | Destination | Expected | Observed | Result |
|---|---|---|---|---|
| HR | Finance workstation | Blocked | Blocked | Pass |
| HR | Finance server | Blocked | Blocked | Pass |
| HR | Shared file server | Allowed | Allowed | Pass |
| Sales | Finance VLAN | Blocked | Blocked | Pass |
| Sales | Management VLAN | Blocked | Blocked | Pass |
| Sales | Shared file server | Allowed | Allowed | Pass |
| Guest | Branch user network | Blocked | Blocked | Pass |
| Guest | Finance VLAN | Blocked | Blocked | Pass |
| Guest | External server | Allowed | Allowed | Pass |
| Branch user | Branch administration | Blocked | Blocked | Pass |
| Branch user | Finance VLAN | Blocked | Blocked | Pass |
| Branch user | Shared file server | Allowed | Allowed | Pass |
| DMZ web server | Branch user | Blocked | Blocked | Pass |
| DMZ web server | External server | Allowed | Allowed | Pass |
| Finance | Finance server | Allowed | Allowed | Pass |
| SOC | Log server | Allowed | Allowed | Pass |
| IT | External server | Allowed | Allowed | Pass |

All 17 recorded segmented-network connectivity checks produced their expected allowed or blocked outcomes.

Management SSH testing is considered separately from these 17 connectivity checks.

---

## Reproducing the Tests

### Prerequisites

- Cisco Packet Tracer
- Basic Cisco IOS knowledge
- Understanding of IPv4 addressing, VLANs and routing

Open the corresponding `.pkt` network files in Cisco Packet Tracer, if included in the repository.

### Network 1 — Baseline Connectivity

Navigate to the HR workstation and open:

**Desktop > Command Prompt**

Execute:

```bash
ping 192.168.10.31
ping 192.168.10.103
```

Expected results:

| Destination | Expected Outcome |
|---|---|
| Finance workstation | Reachable |
| Finance server | Reachable |

These results establish the baseline network's broad internal reachability.

### Network 2 — Segmented Connectivity

Navigate to the HR workstation in the segmented network and execute:

```bash
ping 10.10.20.21
ping 10.10.50.101
ping 10.10.50.102
```

Expected results:

| Destination | Expected Outcome |
|---|---|
| Finance workstation | Blocked |
| Finance server | Blocked |
| Shared file server | Reachable |

These results demonstrate selective access restrictions while preserving approved business connectivity.

### Infrastructure Verification Commands

The following Cisco IOS commands can be used to inspect the relevant network infrastructure.

#### VLAN and Trunk Verification

```bash
show vlan brief
show interfaces trunk
```

#### Layer 3 Interface and Routing Verification

```bash
show ip interface brief
show ip route
```

#### Access Control Verification

```bash
show access-lists
```

#### OSPF Verification

```bash
show ip ospf neighbor
```

#### BGP Verification

```bash
show ip bgp summary
```

---

## Security Evaluation

The results demonstrate that combining VLAN segmentation with explicit access control policies can reduce unnecessary network-level reachability between departments and security zones.

In the baseline architecture, an ordinary HR workstation could communicate directly with Finance resources.

In the segmented architecture, those same categories of communication were restricted while access to the shared file server remained available.

### Security Improvements

| Security Principle | Implementation |
|---|---|
| Least privilege | Selective ACL-based connectivity |
| Network segmentation | Dedicated departmental VLANs |
| Reduced lateral movement opportunities | Restricted internal network paths |
| Management separation | Dedicated management VLAN |
| Guest isolation | Restricted internal guest connectivity |
| Service separation | Dedicated DMZ and server networks |
| Business continuity | Preservation of approved network paths |

The findings support the conclusion that appropriately configured network segmentation can reduce potential opportunities for lateral movement by limiting selected reachable network paths.

---

## Engineering Challenges

The implementation involved several practical infrastructure engineering considerations:

- Maintaining consistent VLAN assignments across switches.
- Configuring access ports and trunk links.
- Establishing inter-VLAN routing.
- Maintaining OSPF and BGP connectivity.
- Applying ACLs to appropriate interfaces and directions.
- Maintaining correct ACL rule ordering.
- Preventing security policies from disrupting legitimate services.
- Troubleshooting connectivity across multiple network segments.
- Validating both permitted and restricted traffic flows.

These considerations highlight the importance of balancing network security, infrastructure availability and operational complexity.

---

## Limitations

This project was implemented within Cisco Packet Tracer and does not represent a production enterprise deployment.

The evaluation primarily uses ICMP connectivity testing. Consequently, the results demonstrate selected network-level reachability outcomes rather than comprehensive application-level security validation.

The project does not claim to demonstrate:

- Prevention of all lateral movement techniques.
- Resistance to real-world exploitation.
- Comprehensive TCP and UDP service isolation.
- Production-level network performance.
- Complete enterprise security coverage.

The 100% recorded test success rate applies only to the 17 documented connectivity scenarios.

Complete exported configurations and paired management SSH screenshots would further strengthen the reproducibility and evidence base.

---

## Future Improvements

Potential extensions to the project include:

| Improvement | Engineering Objective |
|---|---|
| TCP and UDP service testing | Validate application-specific access policies |
| ACL hit-count verification | Improve policy enforcement visibility |
| Python network automation | Automate configuration and validation |
| Ansible | Introduce repeatable infrastructure configuration |
| Automated connectivity testing | Enable network policy regression testing |
| Centralised monitoring | Improve infrastructure observability |
| Dedicated firewall infrastructure | Introduce additional security boundaries |
| Controlled attack simulations | Evaluate lateral movement more directly |
| Cloud network segmentation | Extend architectural principles to cloud environments |
| Configuration exports | Improve reproducibility and configuration auditing |

These are proposed extensions rather than completed implementations.

---

## Project Documentation

The accompanying 22-page technical project report provides detailed documentation of the design, implementation and security evaluation.

The report includes:

- Project objectives and methodology.
- Original Cisco Packet Tracer network topology diagrams.
- Network architecture and addressing plans.
- Infrastructure configuration screenshots.
- Connectivity testing evidence.
- Security evaluation and technical discussion.
- Recorded connectivity test results.
- Technical limitations and future improvements.

---

## Skills Demonstrated

### Network Infrastructure Engineering

- Enterprise network architecture
- Cisco IOS configuration
- Layer 2 and Layer 3 networking
- IPv4 addressing and subnetting
- VLAN segmentation and trunking
- Switch virtual interfaces
- Dynamic routing with OSPF and BGP

### Infrastructure Security

- Network access control
- Extended ACL implementation
- Least-privilege connectivity
- DMZ architecture
- Secure infrastructure management
- Network segmentation and isolation
- Security architecture evaluation

### Engineering and Validation

- Infrastructure troubleshooting
- Configuration validation
- Connectivity testing
- Security policy evaluation
- Technical documentation
- Architecture analysis
- Evidence-based engineering assessment

---

## Conclusion

This project demonstrates how enterprise network architecture can be designed to balance security requirements with operational connectivity.

By transitioning from a flat network to a segmented architecture incorporating VLANs, dynamic routing and explicit access control policies, unnecessary internal reachability was reduced while approved business communication remained available.

All 17 documented segmented-network connectivity checks matched their expected outcomes, demonstrating the effectiveness of the implemented policies within the tested simulation scenarios.

The project establishes a practical foundation for further work in enterprise infrastructure engineering, cloud networking, network automation and infrastructure security.

---

## Author

**Mayur Tyagi**

Individual cybersecurity engineering project completed at the University of Technology Sydney (UTS), 2026.

---

## Disclaimer

This project was developed within an authorised, simulated laboratory environment for educational and professional development purposes.

All network architectures, internal addressing, configurations and testing scenarios represent simulated infrastructure rather than a live enterprise network.
