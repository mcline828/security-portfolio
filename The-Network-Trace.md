# The Network Trace

### Azure Network Traffic and Private Endpoint Investigation

## The Ticket

> "Our new service can reach the customer-data storage account, but I don't understand why or how. Can someone walk me through the network path?"

## Context and Scope

I was tasked with tracing the network path between the application workload and the storage account to determine how connectivity was established despite public network access being disabled.

The investigation was conducted through the Azure Portal using Reader permissions within a live Azure training tenant. I reviewed the network configuration without modifying any resources.

![Investigation methodology](images/5.0.webp)

## The Trace

### 1. The VNet — Where does the traffic originate?

I reviewed the subnet configuration within `vnet-lab-chap5` and identified the address range assigned to `snet-workload`. I also identified the associated network security group and route table. This established where the application traffic originates and which network controls govern its communication.

![Virtual network configuration](images/5.1.webp)

*Figure 5.1 — Workload subnet and its associated network security group and route table.*

### 2. The NSG — What traffic is permitted?

I reviewed the inbound and outbound security rules within `nsg-lab-workload`. The inbound configuration permits HTTPS traffic over TCP port 443 from a single trusted IP address at priority 310, while a deny rule at priority 4000 blocks other inbound internet traffic. Azure evaluates lower priority numbers first. No custom outbound rules were configured, allowing storage-bound traffic through the default `AllowVnetOutBound` rule.

![Network security group rules](images/5.2.webp)

*Figure 5.2 — Inbound security rules restricting internet access to the workload.*

### 3. The Route — Where is the traffic directed?

I examined `rt-lab-workload` and identified a single user-defined route (UDR) directing `0.0.0.0/0` traffic through a virtual appliance for inspection. This configuration is known as forced tunneling. However, Azure selects routes based on the longest matching prefix. In this configuration, the private endpoint's `/32` system route takes precedence over the default `/0` route, allowing storage-bound traffic to bypass the virtual appliance.

![Route table configuration](images/5.3.webp)

*Figure 5.3 — User-defined route directing default traffic through a virtual appliance.*

### 4. The Private Endpoint — How is the storage account reachable?

Although public network access was disabled on the storage account, I identified an associated private endpoint, `pe-lab-storage`. Reviewing its DNS configuration revealed a private IP address assigned to a network interface within the workload subnet. This provides private network connectivity to the storage account and identifies the destination associated with the `/32` system route discussed in the previous step. Access to stored data still requires appropriate authorization.

![Private endpoint configuration](images/5.4.webp)

*Figure 5.4 — Private endpoint DNS configuration and associated network interface.*

### 5. The Name — How does the application locate the endpoint?

Finally, I reviewed the private DNS zone and located an A record corresponding to the storage account. The record pointed to the same private IP address identified in the previous step. When the application requests the storage account by name, Azure DNS follows the public CNAME to the Private Link hostname, which the linked private DNS zone resolves to the endpoint's private IP address.

![Private DNS record](images/5.5.webp)

*Figure 5.5 — Private DNS A record associated with the storage account.*

## Network Traffic Flow

```mermaid
flowchart TD
    A["Application Subnet<br/>Originates storage request"]
    B["DNS Lookup<br/>Public CNAME leads to Private Link name<br/>Linked private zone returns endpoint IP"]
    C["Network Security Group<br/>Permits outbound VNet traffic"]
    D["Route Table<br/>Selects longest matching prefix"]
    E["Private Endpoint<br/>Provides private connectivity"]
    F["Azure Storage Account<br/>Public network access disabled"]
    N["PE /32 system route outranks<br/>0.0.0.0/0 UDR"]
    A -.->|DNS query| B
    B -.->|Private IP returned| A
    A -->|Data traffic| C
    C --> D
    D --> E
    E --> F
    D -.- N
```

*Figure 5.6 — Network path reconstructed from Azure resource configurations. Dashed arrows represent DNS resolution; solid arrows represent application traffic.*

## The Answer — Ticket Response

Your application can reach the storage account because its hostname resolves to a private endpoint located within the application's own subnet. The NSG's default outbound rules permit communication within the virtual network, while the private endpoint's `/32` system route takes precedence over the `0.0.0.0/0` user-defined route. As a result, storage-bound traffic reaches the storage account privately through Azure Private Link without passing through the virtual appliance or traversing the public internet. This explains why connectivity is possible despite public network access being disabled.

## What I Would Flag

Although connectivity is functioning as configured, I recommend confirming with the network team whether bypassing firewall inspection for storage-bound traffic is intentional. The presence of a forced-tunnel route does not guarantee that all outbound traffic is inspected.

---

**Skills Demonstrated:** `Microsoft Azure` · `Virtual Networks (VNet)` · `Network Security Groups (NSG)` · `User-Defined Routes (UDR)` · `Private Endpoints` · `Private DNS` · `Azure Private Link` · `Network Traffic Analysis` · `Network Security Auditing` · `Risk Assessment` · `Technical Documentation`

*Investigation performed in a live Azure training environment using read-only permissions.*
