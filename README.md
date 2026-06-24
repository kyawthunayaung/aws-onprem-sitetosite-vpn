# Enterprise AWS to On-Premises Site-to-Site IPsec VPN Architecture

This repository documents the structural configuration, deployment parameters, and network topology for establishing a secure, encrypted **Hybrid Cloud Infrastructure** utilizing an AWS Site-to-Site VPN Tunnel connected directly to an On-Premises corporate network layer.

---

## 📐 Network Topology & Architecture
* **Cloud Infrastructure Layer:** AWS Virtual Private Cloud (VPC)
* **Cloud Gateway:** Virtual Private Gateway (VGW) attached to the production VPC routing tables.
* **On-Premises Gateway:** Customer Gateway (CGW) mapping the enterprise public IP.
* **Encryption Layer:** IPsec (Internet Protocol Security) Tunneling using Pre-Shared Keys (PSK) and IKEv2 protocols.

---

## 📊 Deployment Artifacts & Reference Status
The active production setup configurations mapped within this environment correspond to the vetted platform monitoring logs below:

* **VPN Connection Alias:** `Prod_VPN`
* **VPN Connection ID:** `vpn-0f654c5e33cdc5a79d`
* **Virtual Private Gateway (VGW):** `vgw-0bf47d04b812fcb3b`
* **Active Routing Gateway Status:** Operational state is flagged as **Available/Up** with live data packets passing through Tunnel 1.

---

## 🛠️ Infrastructure Provisioning Guide (Step-by-Step)

### Step 1: Initialize AWS Customer Gateway (CGW)
Define the remote perimeter target by creating the Customer Gateway mapping the static public IP of your on-premises edge firewall (e.g., Fortinet, Palo Alto, or Cisco ASA).

```bash
# AWS CLI Command to create the Customer Gateway
aws ec2 create-customer-gateway \
    --type ipsec.1 \
    --public-ip <YOUR_ON_PREM_PUBLIC_IP> \
    --bgp-asn 65000



Step 2: Provision Virtual Private Gateway (VGW) & Attach to VPC
Create the cloud-side gateway landing target and associate it permanently with your targeted internal production VPC.

# Create the Virtual Private Gateway
aws ec2 create-virtual-private-gateway --type ipsec.1

# Attach the VGW to your operational Production VPC
aws ec2 attach-virtual-private-gateway \
    --virtual-private-gateway-id vgw-0bf47d04b812fcb3b \
    --vpc-id vpc-xxxxxxxxxxxxxxxxx


Step 3: Establish the Site-to-Site VPN Link
Generate the actual VPN framework connecting the VGW and CGW. This component initializes two highly secure, distinct IPsec tunnels natively.

# Create the Production VPN Connection instance
aws ec2 create-vpn-connection \
    --type ipsec.1 \
    --customer-gateway-id cgw-02710xxxxxxxxxxxx \
    --virtual-private-gateway-id vgw-0bf47d04b812fcb3b


Step 4: Routing Tables Propagation Configuration
To make the private cloud instances talk securely back to the corporate physical headquarters network, ensure route propagation is enabled inside your AWS Subnet Route Tables:

Navigate to VPC Dashboard > Route Tables.
Select your Private Subnet Route Table.
Click the Route Propagation tab and select Edit Route Propagation.
Check the box to enable propagation for Virtual Private Gateway (vgw-0bf47d04b812fcb3b).

🛡️ Enterprise Security & Hardening Baselines
Phase 1 Proposals: Enforced Advanced Encryption Standard (AES-256), SHA-256 hashing, and Diffie-Hellman (DH) Group 14 parameters.

Phase 2 Proposals: Enforced Perfect Forward Secrecy (PFS) with DH Group 14 to maximize tunnel security lifecycles.

Redundancy/High Availability Recommendation: In production layers, configure both Tunnel 1 and Tunnel 2 configurations concurrently on your firewall interface to bypass hardware failures and ensure high-availability failover runtime.

💡 Maintained by Kyaw Thu Nay Aung — Senior Systems & Network Infrastructure Engineer.



