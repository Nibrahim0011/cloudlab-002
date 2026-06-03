# Azure Secure 2-Tier Web Application Lab

## Overview

This project documents the deployment of a secure 2-tier web application architecture in Microsoft Azure.

The lab uses a classic Infrastructure as a Service architecture with two separate network tiers:

1. A public web tier that hosts the front-end web server
2. A private database tier that hosts the back-end database server

The main security goal of this lab is to protect the database server from direct internet access while still allowing the web server to communicate with it privately inside the Azure Virtual Network.

This project demonstrates foundational Azure networking, subnet segmentation, virtual machine deployment, Network Security Group configuration, and private IP connectivity.

---

## Project Objectives

The objectives of this lab were to:

* Build a secure 2-tier architecture in Azure
* Create a Virtual Network with public and private subnets
* Deploy a web server in the public subnet
* Deploy a database server in the private subnet
* Remove public internet exposure from the database server
* Configure Network Security Groups to control traffic
* Allow database access only from the web subnet
* Validate private connectivity between both virtual machines
* Practice secure Azure IaaS design principles

---

## Lab Summary

| Item             | Details                   |
| ---------------- | ------------------------- |
| Cloud Provider   | Microsoft Azure           |
| Lab Type         | Azure IaaS Networking Lab |
| Architecture     | 2-Tier Web Application    |
| Region           | East US                   |
| Operating System | Ubuntu Server 20.04 LTS   |
| Difficulty       | Beginner                  |
| Estimated Time   | 60 Minutes                |

---

## Azure Services Used

This lab used the following Azure services and components:

* Azure Portal
* Azure Resource Groups
* Azure Virtual Network
* Azure Subnets
* Azure Virtual Machines
* Network Security Groups
* Public IP Address
* Private IP Addressing
* SSH
* Azure VM Networking

---

## Architecture Diagram

```mermaid
flowchart TD
    Admin[Administrator / Internet] --> PublicIP[Public IP Address]
    PublicIP --> WebVM[vm-web-01<br>Web Server]

    subgraph AzureVNet[Azure Virtual Network: vnet-lab02<br>10.0.0.0/16]
        subgraph PublicSubnet[Public Subnet: snet-web<br>10.0.1.0/24]
            WebVM
        end

        subgraph PrivateSubnet[Private Subnet: snet-db<br>10.0.2.0/24]
            DBVM[vm-db-01<br>Database Server<br>No Public IP]
        end
    end

    WebVM -->|Private Traffic| DBVM

    WebNSG[Web NSG<br>Allows HTTP 80 and SSH 22] -.-> WebVM
    DBNSG[Database NSG<br>Allows traffic from 10.0.1.0/24] -.-> DBVM
```

---

## Architecture Explanation

The architecture is designed around network separation.

The web server, `vm-web-01`, is deployed into the public subnet named `snet-web`. This subnet uses the address range `10.0.1.0/24`. The web server has a public IP address, which allows administrative access over SSH and web traffic over HTTP.

The database server, `vm-db-01`, is deployed into the private subnet named `snet-db`. This subnet uses the address range `10.0.2.0/24`. The database server does not have a public IP address, which prevents direct access from the internet.

The web server and database server are both inside the same Azure Virtual Network named `vnet-lab02`. Because they are in the same VNet, they can communicate using private IP addresses.

A Network Security Group rule is applied to the database server to allow traffic only from the web subnet. This helps enforce a basic least-privilege network access model.

---

## Resource Naming Convention

| Resource           | Name                  |
| ------------------ | --------------------- |
| Resource Group     | `rg-lab02-[yourname]` |
| Virtual Network    | `vnet-lab02`          |
| Public Subnet      | `snet-web`            |
| Private Subnet     | `snet-db`             |
| Web Server VM      | `vm-web-01`           |
| Database Server VM | `vm-db-01`            |
| SSH Key Pair       | `key-lab02`           |

---

## Network Configuration

| Network Component | Address Range | Purpose                            |
| ----------------- | ------------- | ---------------------------------- |
| Virtual Network   | `10.0.0.0/16` | Main private Azure network         |
| Web Subnet        | `10.0.1.0/24` | Hosts the public-facing web server |
| Database Subnet   | `10.0.2.0/24` | Hosts the private database server  |

---

## Security Design

| Security Control                    | Purpose                                       |
| ----------------------------------- | --------------------------------------------- |
| Separate public and private subnets | Segments the application by tier              |
| Public IP only on web server        | Limits internet exposure to the front end     |
| No public IP on database server     | Blocks direct internet access to the back end |
| Network Security Groups             | Controls allowed inbound traffic              |
| Web-to-database private traffic     | Keeps internal communication inside the VNet  |
| SSH access through web server       | Demonstrates jump-host access behavior        |

---

## Implementation Steps

### Step 1: Create the Virtual Network

A Virtual Network was created to provide the private network foundation for the lab.

Configuration:

| Setting        | Value                 |
| -------------- | --------------------- |
| Resource Group | `rg-lab02-[yourname]` |
| VNet Name      | `vnet-lab02`          |
| Region         | East US               |
| Address Space  | `10.0.0.0/16`         |

Two subnets were created inside the VNet:

| Subnet     | CIDR Range    | Purpose               |
| ---------- | ------------- | --------------------- |
| `snet-web` | `10.0.1.0/24` | Public web tier       |
| `snet-db`  | `10.0.2.0/24` | Private database tier |

---

### Step 2: Deploy the Web Server

A Linux virtual machine named `vm-web-01` was deployed into the public web subnet.

Configuration:

| Setting               | Value                   |
| --------------------- | ----------------------- |
| VM Name               | `vm-web-01`             |
| Image                 | Ubuntu Server 20.04 LTS |
| Size                  | Standard_B1s            |
| Subnet                | `snet-web`              |
| Public IP             | Enabled                 |
| Allowed Inbound Ports | HTTP 80 and SSH 22      |
| Key Pair              | `key-lab02`             |

The web server represents the public-facing front end of the application.

---

### Step 3: Deploy the Database Server

A second Linux virtual machine named `vm-db-01` was deployed into the private database subnet.

Configuration:

| Setting   | Value                   |
| --------- | ----------------------- |
| VM Name   | `vm-db-01`              |
| Image     | Ubuntu Server 20.04 LTS |
| Size      | Standard_B1s            |
| Subnet    | `snet-db`               |
| Public IP | None                    |
| Key Pair  | `key-lab02`             |

The most important security configuration in this step was setting the database server public IP to **None**.

This prevents direct SSH access from the internet and keeps the database server private.

---

### Step 4: Validate Private Connectivity

Since the database server has no public IP address, it cannot be accessed directly from a local computer.

The web server is used as the initial access point.

SSH into the web server:

```bash
ssh -i key-lab02.pem azureuser@[public-ip-of-web]
```

From inside the web server, test connectivity to the database server using the database server private IP:

```bash
ping 10.0.2.4
```

A successful ping confirms that the web server can communicate with the database server privately inside the Azure Virtual Network.

---

### Step 5: Configure the Database Network Security Group

A Network Security Group rule was created to allow traffic from the web subnet to the database server.

Rule configuration:

| Setting          | Value              |
| ---------------- | ------------------ |
| Rule Name        | `Allow-Web-Subnet` |
| Source           | IP Addresses       |
| Source IP Range  | `10.0.1.0/24`      |
| Source Port      | `*`                |
| Destination      | Any                |
| Destination Port | `*`                |
| Action           | Allow              |
| Priority         | 100                |

This rule explicitly allows traffic from the web subnet to the database tier.

In a real production environment, the destination port should be restricted to the specific database service port instead of allowing all ports.

Examples:

| Database Type        | Port   |
| -------------------- | ------ |
| MySQL                | `3306` |
| PostgreSQL           | `5432` |
| Microsoft SQL Server | `1433` |

---

## Validation Checklist

The lab was validated by confirming the following:

* The Virtual Network was created successfully
* The web subnet was created with `10.0.1.0/24`
* The database subnet was created with `10.0.2.0/24`
* The web VM was deployed into `snet-web`
* The database VM was deployed into `snet-db`
* The web VM had a public IP address
* The database VM had no public IP address
* SSH access to the web VM worked
* The web VM could ping the database VM private IP
* The database NSG allowed traffic from the web subnet

---

## Security Concepts Demonstrated

This lab demonstrates the following cloud security concepts:

* Network segmentation
* Public and private subnet design
* Least-privilege network access
* Infrastructure as a Service security
* Private IP communication
* Internet exposure reduction
* Network Security Group rule configuration
* Jump-host access pattern
* Defense-in-depth architecture

---

## Troubleshooting

### Issue: Ping to Database Server Fails

Possible causes:

* The database VM was deployed into the wrong subnet
* The web VM and database VM are not in the same Virtual Network
* The wrong private IP address was used
* NSG rules are blocking traffic
* The operating system firewall is blocking ICMP traffic

Fix:

* Confirm `vm-db-01` is in `snet-db`
* Confirm both VMs are in `vnet-lab02`
* Confirm the database VM private IP address
* Review inbound and outbound NSG rules
* Retest connectivity from inside `vm-web-01`

---

### Issue: Cannot SSH Directly into the Database Server

This is expected.

The database server does not have a public IP address. Because of this, it cannot be reached directly from the internet.

Secure access options include:

* SSH into the web server first
* Use a dedicated jump box
* Use Azure Bastion
* Use private connectivity through VPN or ExpressRoute in larger environments

---

### Issue: Storage Account Name or Resource Name Conflict

If a resource name is unavailable, adjust the name while keeping the naming convention clear and consistent.

Example:

```text
rg-lab02-nabil
vnet-lab02
vm-web-01
vm-db-01
```

---

## Cleanup Steps

To avoid unnecessary Azure charges, delete the lab resource group after completing the lab.

Steps:

1. Go to **Resource Groups**
2. Select `rg-lab02-[yourname]`
3. Click **Delete resource group**
4. Type the resource group name to confirm
5. Click **Delete**

Deleting the resource group removes the VNet, subnets, virtual machines, disks, NICs, public IP address, and Network Security Groups created for this lab.

---

## Recommended Screenshots

To make this GitHub project stronger, add screenshots of:

1. Resource group overview
2. Virtual Network overview
3. `snet-web` subnet configuration
4. `snet-db` subnet configuration
5. `vm-web-01` overview showing public IP
6. `vm-db-01` overview showing no public IP
7. Database VM private IP address
8. NSG inbound rule named `Allow-Web-Subnet`
9. SSH session into the web server
10. Successful ping from web VM to database VM
11. Resource group cleanup screen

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
├── screenshots/
│   ├── 01-resource-group.png
│   ├── 02-virtual-network.png
│   ├── 03-web-subnet.png
│   ├── 04-database-subnet.png
│   ├── 05-web-vm-public-ip.png
│   ├── 06-database-vm-no-public-ip.png
│   ├── 07-nsg-allow-web-subnet.png
│   └── 08-ping-db-from-web.png
│
└── notes/
    └── troubleshooting-notes.md
```

---

## What I Learned

This lab helped reinforce how Azure networking can be used to separate public-facing resources from private back-end systems.

Key lessons learned:

* A database server should not be directly exposed to the internet
* Public and private subnet separation improves security
* Network Security Groups help enforce traffic control
* Private IP communication keeps internal traffic inside the VNet
* A public web server can act as a controlled access point to private resources
* Clear resource naming makes cloud environments easier to manage
* Resource cleanup is important for cost control and security hygiene

---

## Portfolio Summary

Built and documented a secure 2-tier Azure web application architecture using a Virtual Network, public web subnet, private database subnet, Ubuntu virtual machines, private IP connectivity, and Network Security Groups. The lab demonstrated how to reduce database exposure, control traffic between application tiers, and validate private communication inside an Azure Virtual Network.

---

## Resume Bullet

* Built and documented a secure 2-tier Azure IaaS architecture using a Virtual Network, public and private subnets, Ubuntu virtual machines, private IP connectivity, and Network Security Groups to restrict database server access to the web subnet and reduce direct internet exposure.

---

## Future Improvements

Future improvements for this lab could include:

* Replace direct SSH exposure with Azure Bastion
* Restrict SSH access to a trusted source IP
* Use Just-in-Time VM access through Microsoft Defender for Cloud
* Limit database NSG rules to specific database ports
* Deploy an actual database service on the private VM
* Add Azure Monitor and Log Analytics
* Enable Microsoft Defender for Servers
* Store secrets in Azure Key Vault
* Automate deployment using Terraform or Bicep
* Add a load balancer for web tier availability

---

## Disclaimer

This lab was completed for educational and portfolio purposes. It demonstrates beginner-level Azure network security concepts and should be further hardened before being used in a production environment.
