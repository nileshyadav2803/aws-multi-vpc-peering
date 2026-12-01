<div align="center">

# AWS Multi-VPC Connectivity Using VPC Peering

### Build private IPv4 connectivity between two isolated AWS VPCs

<p>
  <img src="https://img.shields.io/badge/Cloud-AWS-orange?logo=amazonaws&logoColor=white" alt="AWS badge" />
  <img src="https://img.shields.io/badge/Networking-Amazon%20VPC-blue" alt="Amazon VPC badge" />
  <img src="https://img.shields.io/badge/Compute-EC2-orange" alt="EC2 badge" />
  <img src="https://img.shields.io/badge/Connectivity-VPC%20Peering-5C6BC0" alt="VPC Peering badge" />
  <img src="https://img.shields.io/badge/Validation-4%2F4%20ICMP%20replies-success" alt="Validation badge" />
</p>

**Hands-on AWS networking lab | Same-Region VPC Peering | ICMP connectivity validation**

</div>

---

## Project Overview

This project demonstrates how to connect two separate Amazon Virtual Private Clouds (VPCs) using **VPC Peering** and route traffic between EC2 instances through their **private IPv4 addresses**.

I created a Test VPC and a Production VPC with non-overlapping IPv4 CIDR blocks, deployed one EC2 instance in each VPC, established and accepted a peering connection, configured reciprocal routes, and allowed ICMP traffic from the peer VPC CIDR in each instance's security group.

The final connectivity test was successful: **4 ICMP packets transmitted, 4 received, and 0% packet loss**.

> **Project scope:** The completed project is the VPC Peering implementation and the successful private-IP ping validation documented in screenshots S01–S29.

## At a Glance

| Item | Test environment | Production environment |
|---|---|---|
| VPC name | `test-vpc` | `prod-vpc` |
| VPC CIDR | `10.0.0.0/16` | `192.168.0.0/16` |
| Public subnet | `test-public-subnet` — `10.0.0.0/24` | `prod-public-subnet` — `192.168.0.0/24` |
| EC2 instance | `test-instance` | `prod-instance` |
| Private IPv4 | `10.0.0.254` | `192.168.0.105` |
| Route table | `test-route` | `prod-route` |

| Peering detail | Value |
|---|---|
| Connection name | `test-prod-peering` |
| Peering connection ID | `pcx-0a6e9bcb8157b30b3` |
| Region | `ap-southeast-2` (Asia Pacific — Sydney) |
| Final state captured | `Active` |

## Network Architecture

The two VPCs remain separate networks. The VPC Peering connection provides the private network path between them. Each route table has a specific route for the other VPC's CIDR, with the peering connection as the target.

```mermaid
flowchart LR
    subgraph TEST["TEST VPC · 10.0.0.0/16"]
        direction TB
        T_SUB["Public subnet<br/>10.0.0.0/24"]
        T_EC2["EC2 · test-instance<br/>Private IPv4: 10.0.0.254"]
        T_RT["test-route<br/>192.168.0.0/16 → VPC Peering<br/>0.0.0.0/0 → Test IGW"]
        T_IGW["Internet Gateway<br/>test-igw"]
        T_SUB --> T_EC2
        T_EC2 --- T_RT
        T_RT -. "Default internet route" .-> T_IGW
    end

    PCX{{"VPC Peering<br/>test-prod-peering<br/>Active"}}

    subgraph PROD["PRODUCTION VPC · 192.168.0.0/16"]
        direction TB
        P_SUB["Public subnet<br/>192.168.0.0/24"]
        P_EC2["EC2 · prod-instance<br/>Private IPv4: 192.168.0.105"]
        P_RT["prod-route<br/>10.0.0.0/16 → VPC Peering<br/>0.0.0.0/0 → Prod IGW"]
        P_IGW["Internet Gateway<br/>prod-igw"]
        P_SUB --> P_EC2
        P_EC2 --- P_RT
        P_RT -. "Default internet route" .-> P_IGW
    end

    T_RT <--> |"Peering route to 192.168.0.0/16"| PCX
    PCX <--> |"Peering route to 10.0.0.0/16"| P_RT

    classDef vpc fill:#102b46,stroke:#4ea5d9,color:#ffffff,stroke-width:1.5px;
    classDef link fill:#342b57,stroke:#a78bfa,color:#ffffff,stroke-width:2px;
    class T_SUB,T_EC2,T_RT,T_IGW,P_SUB,P_EC2,P_RT,P_IGW vpc;
    class PCX link;
```

## Network Design

### 1. CIDR and instance addressing

| Component | Test VPC | Production VPC |
|---|---|---|
| VPC IPv4 CIDR | `10.0.0.0/16` | `192.168.0.0/16` |
| Subnet IPv4 CIDR | `10.0.0.0/24` | `192.168.0.0/24` |
| EC2 private IPv4 | `10.0.0.254` | `192.168.0.105` |
| Subnet type in the lab | Public | Public |

The VPC CIDR blocks do not overlap, which is a requirement for establishing VPC Peering between these VPCs.

### 2. Route table configuration

The route tables contain the VPC-local route, a default route to that VPC's Internet Gateway, and a route for the peer VPC CIDR through the peering connection.

**Test VPC — `test-route`**

| Destination | Target | Purpose |
|---|---|---|
| `10.0.0.0/16` | `local` | Communication within Test VPC |
| `192.168.0.0/16` | `pcx-0a6e9bcb8157b30b3` | Route to Production VPC through peering |
| `0.0.0.0/0` | Test Internet Gateway | Default internet route |

**Production VPC — `prod-route`**

| Destination | Target | Purpose |
|---|---|---|
| `192.168.0.0/16` | `local` | Communication within Production VPC |
| `10.0.0.0/16` | `pcx-0a6e9bcb8157b30b3` | Return/peer route to Test VPC |
| `0.0.0.0/0` | Production Internet Gateway | Default internet route |

### 3. Security group configuration for the ping test

ICMP inbound access was added using the **other VPC's CIDR** as the source.

| Instance | Inbound type | Protocol | Source |
|---|---|---|---|
| `test-instance` | All ICMP - IPv4 | ICMP | `192.168.0.0/16` |
| `prod-instance` | All ICMP - IPv4 | ICMP | `10.0.0.0/16` |

**Security note:** The captured lab security groups also show HTTP (TCP 80) and SSH (TCP 22) inbound rules with source `0.0.0.0/0`. That was the recorded lab configuration, not a production security recommendation. In a real deployment, restrict SSH to trusted administrative IPs or a controlled access path, and expose HTTP only as required.

## Implementation Walkthrough

1. **Create the Test VPC** with CIDR `10.0.0.0/16` and its public subnet `10.0.0.0/24`.
2. **Create and attach the Test Internet Gateway**, then configure `test-route` and associate it with `test-public-subnet`.
3. **Create the Production VPC** with CIDR `192.168.0.0/16` and its public subnet `192.168.0.0/24`.
4. **Create and attach the Production Internet Gateway**, then configure `prod-route` and associate it with `prod-public-subnet`.
5. **Launch the EC2 instances** and confirm both instances are running.
6. **Create the VPC Peering request** from `test-vpc` to `prod-vpc`, then accept the request.
7. **Configure reciprocal peering routes** in both VPC route tables.
8. **Add peer-CIDR ICMP inbound rules** to the two EC2 security groups.
9. **Validate private IPv4 connectivity** from the Test EC2 instance to the Production EC2 instance.

## Connectivity Validation

The ping was run from the Test EC2 instance to the Production EC2 instance using the destination's private IPv4 address.

```bash
ping -c 4 192.168.0.105
```

**Observed result in screenshot S29:**

```text
4 packets transmitted, 4 received, 0% packet loss
```

| Test detail | Value |
|---|---|
| Source instance | `test-instance` |
| Source private IPv4 | `10.0.0.254` |
| Destination instance | `prod-instance` |
| Destination private IPv4 | `192.168.0.105` |
| Protocol tested | ICMP (ping) |
| Packets sent | 4 |
| Packets received | 4 |
| Packet loss | 0% |

This confirms that ICMP echo requests and replies passed between the two EC2 instances over the configured VPC Peering path at the time of testing. A successful ping validates ICMP connectivity only; it does not automatically prove that SSH, HTTP, or other application ports are reachable.

## Evidence Gallery

The screenshots below document the implementation in sequence. AWS account identifiers and temporary public IPv4 addresses have been redacted from the shared evidence; the private IPv4 addresses used for the connectivity test remain visible where relevant.

<details>
<summary><strong>Stage 1 — Test VPC foundation (S01–S09)</strong></summary>

**S01 — Create Test VPC**

![S01 — Test VPC created](screenshots/S01-Created-first-VPC.png)

**S02 — Create Test public subnet**

![S02 — Test public subnet](screenshots/S02-Created-test-public-subnet.png)

**S03 — Launch Test EC2 instance**

![S03 — Test EC2 instance](screenshots/S03-created-test-instance.png)

**S04 — Create Test Internet Gateway**

![S04 — Test Internet Gateway created](screenshots/S04-Created-internet-gateway.png)

**S05 — Select Test VPC for Internet Gateway attachment**

![S05 — Attach Test IGW](screenshots/S05-internet-gateway-attached-to-vpc.png)

**S06 — Confirm Test Internet Gateway attachment**

![S06 — Test IGW attached](screenshots/S06-attached-igw-to-vpc.png)

**S07 — Create Test route table**

![S07 — Test route table](screenshots/S07-Created-Route-Table.png)

**S08 — Associate Test public subnet with route table**

![S08 — Test subnet association](screenshots/S08-Route-table-association-with-public-subnet.png)

**S09 — Add default route to Test Internet Gateway**

![S09 — Test default route](screenshots/S09-Route-table-attached-to-internet-gateway.png)

</details>

<details>
<summary><strong>Stage 2 — Production VPC foundation (S10–S18)</strong></summary>

**S10 — Create Production VPC**

![S10 — Production VPC created](screenshots/S10-Created-second-vpc.png)

**S11 — Create Production public subnet**

![S11 — Production public subnet](screenshots/S11-Created-prod-public-subnet.png)

**S12 — Create Production Internet Gateway**

![S12 — Production IGW created](screenshots/S12-created-prod-internet-gateway.png)

**S13 — Create Production route table**

![S13 — Production route table](screenshots/S13-Created-prod-route-table.png)

**S14 — Associate Production public subnet with route table**

![S14 — Production subnet association](screenshots/S14-prod-subnet-association.png)

**S15 — Attach Production Internet Gateway**

![S15 — Production IGW attached](screenshots/S15-prod-internet-gateway-attached-to-prod-vpc.png)

**S16 — Add default route to Production Internet Gateway**

![S16 — Production default route](screenshots/S16-prod-route-attached-to-internet-gateway.png)

**S17 — Launch Production EC2 instance**

![S17 — Production EC2 instance](screenshots/S17-Created-prod-instance.png)

**S18 — Confirm both EC2 instances are running**

![S18 — Both EC2 instances running](screenshots/S18-Both-instance-running.png)

</details>

<details>
<summary><strong>Stage 3 — Peering request and acceptance (S19–S24)</strong></summary>

**S19 — Initial ping command before peering setup**

![S19 — Initial ping attempt](screenshots/S19-before-peering-ping.png)

**S20 — No peering connection existed before setup**

![S20 — No peering connection found](screenshots/S20-No-peering-connection-found.png)

**S21 — Request VPC Peering connection**

![S21 — Peering request](screenshots/S21-Requested-peering-connection.png)

**S22 — Peering request pending acceptance**

![S22 — Pending peering request](screenshots/S22-pending-peering-request.png)

**S23 — Accept VPC Peering request**

![S23 — Peering acceptance confirmation](screenshots/S23-vpc-peering-acceptance-confirmation-pop-up.png)

**S24 — Confirm VPC Peering status is Active**

![S24 — VPC Peering active](screenshots/S24-vpc-peering-succesful.png)

</details>

<details>
<summary><strong>Stage 4 — Reciprocal routing and ICMP permissions (S25–S28)</strong></summary>

**S25 — Add Production CIDR route to Test route table through VPC Peering**

![S25 — Test route to peer](screenshots/S25-routing-test-route-to-prod-peering-connection.png)

**S26 — Add Test CIDR route to Production route table through VPC Peering**

![S26 — Production route to peer](screenshots/S26-routing-prod-route-to-prod-peering-connection.png)

**S27 — Allow ICMP from Production VPC CIDR in Test EC2 security group**

![S27 — Test EC2 ICMP rule](screenshots/S27-Add-ICMP-inbound-to-test-instance.png)

**S28 — Allow ICMP from Test VPC CIDR in Production EC2 security group**

![S28 — Production EC2 ICMP rule](screenshots/S28-Add-ICMP-inbound-to-prod-instance.png)

</details>

<details>
<summary><strong>Stage 5 — Successful private IPv4 connectivity test (S29)</strong></summary>

**S29 — Four ping replies received; zero packet loss**

![S29 — Successful private IPv4 ping](screenshots/S29-after-peering-ping-successful.png)

</details>

## Key Learnings

- Planned non-overlapping IPv4 CIDR blocks for two separate VPCs.
- Created VPCs, public subnets, Internet Gateways, and custom route tables.
- Created and accepted a same-Region VPC Peering connection.
- Configured reciprocal routes so each VPC had a route to the peer VPC CIDR.
- Used Security Group inbound rules to permit ICMP from the peer VPC CIDR.
- Used Linux `ping` to validate private IPv4 connectivity and interpreted packet-loss results.
- Distinguished routing configuration from Security Group traffic permissions.

## Cleanup and Current State

After capturing the project evidence, the lab resources were decommissioned. The repository is a record of the completed configuration and test results; it is not a currently running AWS deployment.

## Repository Contents

```text
aws-multi-vpc-peering/
├── README.md
├── .gitignore
└── screenshots/
    ├── S01 ... S29
```

## Author

**Nilesh Yadav**  
AWS Cloud & Networking hands-on project

---

<div align="center">

**Built to practice AWS networking fundamentals through hands-on implementation.**

</div>
