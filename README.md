## Watch me do the lab HERE

https://www.loom.com/share/3b5054f4a2194593b600dfe542c77df5

# Lab 02 — Building a Secure 2-Tier Web Application in Azure

Azure Virtual Network · Public and Private Subnets · Ubuntu Virtual Machines · Network Security Groups · IaaS Security

**Author:** Nabil Ibrahim
**Difficulty:** Beginner
**Estimated Time:** 60 Minutes
**Platform:** Microsoft Azure
**Service Model:** Infrastructure as a Service
**Primary Focus:** Azure Network Security

---

## Overview

In this lab, I built a secure 2-tier web application architecture in Microsoft Azure.

The lab uses a classic **Infrastructure as a Service** design with two separate tiers:

1. A public web tier for the front-end web server
2. A private database tier for the back-end database server

The main goal of this lab was to protect the database server from direct internet access while still allowing the web server to communicate with it privately inside the Azure Virtual Network.

This lab demonstrates foundational Azure networking, subnet segmentation, virtual machine deployment, private IP communication, and Network Security Group configuration.

---

## Architecture Diagram

```text
                         INTERNET / ADMIN
                               │
                               ▼
                        Public IP Address
                               │
                               ▼
                        vm-web-01
                    Public Web Server
                    Subnet: snet-web
                       10.0.1.0/24
                               │
                               │ Private VNet Traffic
                               ▼
                        vm-db-01
                  Private Database Server
                    Subnet: snet-db
                       10.0.2.0/24
                       No Public IP
```

### Azure Network Flow

```text
Internet/Admin → Public IP → vm-web-01 → Private IP Traffic → vm-db-01
```

### Logical Azure Architecture

```text
Azure Virtual Network: vnet-lab02
Address Space: 10.0.0.0/16

├── Public Subnet: snet-web
│   └── vm-web-01
│       ├── Public IP: Yes
│       └── Allowed Ports: SSH 22, HTTP 80
│
└── Private Subnet: snet-db
    └── vm-db-01
        ├── Public IP: No
        └── Access: Only from Web Subnet
```

> Key Concept: The database server is intentionally deployed without a public IP address to reduce exposure and prevent direct internet access.

---

## Objectives

By completing this lab, I was able to:

* Create an Azure Virtual Network
* Configure public and private subnets
* Deploy a web server into the public subnet
* Deploy a database server into the private subnet
* Remove public internet exposure from the database server
* Use private IP communication between Azure VMs
* Configure Network Security Groups to control traffic
* Allow database access only from the web subnet
* Validate internal connectivity between tiers
* Practice secure Azure IaaS architecture design

---

## Why This Lab Matters

| Area             | Real-World Relevance                                                        |
| ---------------- | --------------------------------------------------------------------------- |
| Cloud Networking | Demonstrates how Azure VNets and subnets organize cloud resources           |
| Network Security | Shows how to separate public and private workloads                          |
| IaaS Security    | Builds secure virtual machine architecture in Azure                         |
| Least Privilege  | Limits database access to only the required source subnet                   |
| Defense-in-Depth | Adds multiple layers of protection using subnet design and NSGs             |
| Interview Value  | Shows practical understanding of Azure networking and security fundamentals |

---

## Prerequisites

Before starting this lab, I needed:

* An active Azure subscription
* Access to the Azure Portal
* Terminal installed
* SSH key access
* Completed Week 2 Azure video modules
* Basic understanding of virtual machines and networking

---

## Lab Variables and Naming Conventions

| Resource             | Value                 |
| -------------------- | --------------------- |
| Resource Group       | `rg-lab02-[yourname]` |
| Virtual Network      | `vnet-lab02`          |
| VNet Address Space   | `10.0.0.0/16`         |
| Public Subnet        | `snet-web`            |
| Public Subnet Range  | `10.0.1.0/24`         |
| Private Subnet       | `snet-db`             |
| Private Subnet Range | `10.0.2.0/24`         |
| Web VM               | `vm-web-01`           |
| Database VM          | `vm-db-01`            |
| SSH Key Pair         | `key-lab02`           |
| Region               | `East US`             |

---

## Step 1 — Create the Virtual Network

The first step was to create the network foundation for the lab.

A Virtual Network was created to provide private network space for the two-tier application.

### Configuration

| Setting        | Value                 |
| -------------- | --------------------- |
| Resource Group | `rg-lab02-[yourname]` |
| VNet Name      | `vnet-lab02`          |
| Region         | `East US`             |
| Address Space  | `10.0.0.0/16`         |

Two subnets were created inside the Virtual Network.

| Subnet     | Address Range | Purpose               |
| ---------- | ------------- | --------------------- |
| `snet-web` | `10.0.1.0/24` | Public web tier       |
| `snet-db`  | `10.0.2.0/24` | Private database tier |

### Why This Matters

Separating resources into different subnets allows traffic to be controlled by tier.

The web subnet is used for the internet-facing server, while the database subnet is used for the private back-end server.

---

## Step 2 — Deploy the Web Server

Next, I deployed the front-end web server.

The web server was placed in the public subnet because it is the only server that should be reachable from the internet.

### Configuration

| Setting               | Value                     |
| --------------------- | ------------------------- |
| VM Name               | `vm-web-01`               |
| Image                 | `Ubuntu Server 20.04 LTS` |
| Size                  | `Standard_B1s`            |
| Subnet                | `snet-web`                |
| Public IP             | `Enabled`                 |
| Allowed Inbound Ports | `HTTP 80` and `SSH 22`    |
| Key Pair              | `key-lab02`               |

### Purpose

The web server acts as the public entry point into the environment.

It can be accessed using its public IP address, while also being able to communicate with private resources inside the Azure Virtual Network.

---

## Step 3 — Deploy the Database Server

Then, I deployed the back-end database server.

The database server was placed in the private subnet.

### Configuration

| Setting   | Value                     |
| --------- | ------------------------- |
| VM Name   | `vm-db-01`                |
| Image     | `Ubuntu Server 20.04 LTS` |
| Size      | `Standard_B1s`            |
| Subnet    | `snet-db`                 |
| Public IP | `None`                    |
| Key Pair  | `key-lab02`               |

### Critical Security Decision

The most important configuration was setting the database VM public IP to:

```text
None
```

This keeps the database server private and prevents direct internet access.

---

## Step 4 — Validate Connectivity Using the Web Server as a Jump Point

Because the database server has no public IP address, I could not connect to it directly from my local computer.

Instead, I first connected to the web server and then tested private connectivity from the web server to the database server.

### SSH into the Web Server

```bash
ssh -i key-lab02.pem azureuser@[public-ip-of-web]
```

### Ping the Database Server from the Web Server

```bash
ping 10.0.2.4
```

A successful ping confirmed that both servers were connected privately inside the same Azure Virtual Network.

### What This Proved

This validated that:

* The web VM was reachable through its public IP
* The database VM was not directly exposed to the internet
* The web VM could communicate with the database VM using private IP addressing
* The subnet design worked as intended

---

## Step 5 — Configure the Database Network Security Group

The final security step was configuring a Network Security Group rule for the database server.

The goal was to allow traffic from the web subnet while keeping the database server protected from direct public access.

### NSG Rule Configuration

| Setting          | Value              |
| ---------------- | ------------------ |
| Rule Name        | `Allow-Web-Subnet` |
| Source           | `IP Addresses`     |
| Source IP Range  | `10.0.1.0/24`      |
| Source Port      | `*`                |
| Destination      | `Any`              |
| Destination Port | `*`                |
| Action           | `Allow`            |
| Priority         | `100`              |

### Why This Rule Matters

This rule explicitly allows traffic from the web subnet to reach the database server.

In a production environment, the destination port should be limited to the actual database service port instead of allowing all ports.

Examples:

| Database             | Port   |
| -------------------- | ------ |
| MySQL                | `3306` |
| PostgreSQL           | `5432` |
| Microsoft SQL Server | `1433` |

---

## Security Notes

This lab demonstrates several important cloud security principles.

### Database Isolation

The database server does not have a public IP address.

This reduces risk by preventing direct internet access to the back-end tier.

---

### Public and Private Subnet Segmentation

The web server and database server are placed in separate subnets.

This makes the architecture easier to secure, monitor, and scale.

---

### Network Security Groups

NSGs are used to control what traffic is allowed into the database tier.

This supports least-privilege network access.

---

### Controlled Access Path

The web server acts as the controlled access point.

The database server can only be reached privately through the Azure network path.

---

## Troubleshooting

### Issue: Ping to Database Server Fails

Possible causes:

* The database VM was deployed into the wrong subnet
* The two VMs are not in the same Virtual Network
* The wrong private IP address was used
* NSG rules are blocking traffic
* The operating system firewall is blocking ICMP

Fix:

* Confirm `vm-db-01` is in `snet-db`
* Confirm both VMs are in `vnet-lab02`
* Confirm the private IP address of `vm-db-01`
* Review NSG inbound and outbound rules
* Retest the ping from inside `vm-web-01`

---

### Issue: Cannot SSH Directly into the Database Server

This is expected.

The database VM does not have a public IP address, so it cannot be reached directly from a local computer.

Recommended secure access options:

* Use the web VM as a jump point
* Use Azure Bastion
* Use a dedicated jump box
* Use VPN or ExpressRoute for private access in larger environments

---

### Issue: Private Key Access

To SSH from the web VM into the database VM, the private key may be needed on the web VM.

Security note:

Avoid storing private keys on public-facing servers when possible.

A better production approach would be:

* Azure Bastion
* Just-in-Time VM access
* Managed identities
* Privileged access controls

---

## Cleanup

After completing the lab, I deleted the resource group to remove all resources created during the project.

### Cleanup Steps

1. Go to **Resource Groups**.
2. Select `rg-lab02-[yourname]`.
3. Click **Delete resource group**.
4. Type the resource group name to confirm.
5. Click **Delete**.

Deleting the resource group removes:

* Virtual Network
* Subnets
* Virtual Machines
* Disks
* Network Interfaces
* Public IP address
* Network Security Groups

---

## Skills Demonstrated

This lab demonstrates hands-on experience with:

* Azure Virtual Networks
* Azure subnet design
* Public and private subnet segmentation
* Azure Virtual Machines
* Ubuntu VM deployment
* SSH access
* Public IP and private IP addressing
* Network Security Groups
* Secure 2-tier architecture
* IaaS security fundamentals
* Cloud network troubleshooting
* Azure resource cleanup

---

## What I Learned

This lab helped me understand how to build a more secure Azure architecture by separating public-facing resources from private back-end systems.

Key takeaways:

* Not every server should have a public IP address
* Databases should be placed in private networks when possible
* Public and private subnet design improves security
* Network Security Groups help control traffic flow
* Private IP communication keeps internal traffic inside Azure
* A jump-host model can be used to reach private resources
* Secure design starts at the network layer

---

## Portfolio Summary

Built and documented a secure 2-tier Azure IaaS architecture using a Virtual Network, public web subnet, private database subnet, Ubuntu virtual machines, private IP communication, and Network Security Groups. The project demonstrated how to reduce database exposure, segment network tiers, and allow controlled communication between a public web server and private database server.

---

## Resume Bullet

* Built and documented a secure 2-tier Azure IaaS architecture using public and private subnets, Ubuntu virtual machines, private IP connectivity, and Network Security Groups to restrict database server access to the web subnet and reduce direct internet exposure.

---

## Recommended Repository Structure

```text
azure-secure-2tier-web-application/
│
├── README.md
│
├── diagrams/
│   └── architecture-diagram.md
│
└── screenshots/
    ├── 01-resource-group.png
    ├── 02-virtual-network.png
    ├── 03-web-subnet.png
    ├── 04-database-subnet.png
    ├── 05-web-vm-public-ip.png
    ├── 06-database-vm-no-public-ip.png
    ├── 07-db-private-ip.png
    ├── 08-nsg-allow-web-subnet.png
    └── 09-ping-db-from-web.png
```

---

## Screenshots to Include

To make this project stronger on GitHub, I would include screenshots of:

1. Resource group overview
2. Virtual Network overview
3. Web subnet configuration
4. Database subnet configuration
5. Web VM overview showing public IP
6. Database VM overview showing no public IP
7. Database VM private IP address
8. NSG inbound rule named `Allow-Web-Subnet`
9. Terminal showing SSH into the web server
10. Terminal showing successful ping to the database private IP
11. Resource group cleanup screen

---

## Future Improvements

Future improvements for this lab could include:

* Use Azure Bastion instead of direct SSH
* Restrict SSH access to a trusted IP address
* Add Microsoft Defender for Cloud recommendations
* Enable Just-in-Time VM access
* Limit database traffic to a specific database port
* Install an actual database service on `vm-db-01`
* Add Azure Monitor and Log Analytics
* Store credentials in Azure Key Vault
* Automate deployment using Bicep or Terraform
* Add a load balancer for the web tier

---

## Disclaimer

This lab was completed for educational and portfolio purposes. It demonstrates beginner-level Azure networking and security concepts and should be further hardened before being used in a production environment.
