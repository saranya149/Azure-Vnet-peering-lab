# Azure VNet Peering Lab

Connects two Azure VNets in different regions using Global VNet Peering and verifies private SSH connectivity between VMs.

## Architecture
- **saranya-vnet1** (Canada Central, `10.0.0.0/16`): `jumpbox-1` (public), `saranya-private-vm1` (`10.0.2.4`)
- **saranya-vnet2** (Central India, `192.168.0.0/16`): `saranya-private-vm2` (`192.168.2.4`)

## Requirements
- Azure subscription
- Two regions
- Non-overlapping address spaces
- SSH (port 22) allowed in the NSG
- AlmaLinux 9 VMs (`Standard_D2s_v3`)

## How to Use
1. Create the resource groups and both VNets with public and private subnets.
2. Deploy `jumpbox-1` (public IP), `saranya-private-vm1`, and `saranya-private-vm2` (no public IP).
3. Test before peering: from `saranya-private-vm1`, run `ssh saranya@192.168.2.4`. It times out.
4. Add peering: `saranya-vnet1` > Peerings > Add, with the remote VNet set to `saranya-vnet2`. Enable access in both directions.
5. Confirm the status shows **Connected** and **Fully Synchronized**.
6. Test again: `ssh saranya@192.168.2.4` now works, and `hostname -i` returns `192.168.2.4`.

## Workflow
Create RG → VNets → Subnets → VMs → Test (fails) → Peering → Test (works)

## Use Cases
- Frontend-to-backend VNet connectivity
- Dev/Test/Prod separation
- Hub-and-spoke design
- Multi-region apps and disaster recovery

## Advantages
- Private traffic over the Microsoft backbone
- Low latency, no gateway needed
- Simple setup and cost-effective
- Works across regions and subscriptions

## Disadvantages
- Address spaces cannot overlap
- Not transitive
- Data transfer charges apply, higher for global peering
- NSGs and firewalls are still needed

## Author
**Saranya T** | [GitHub](https://github.com/saranya149)
