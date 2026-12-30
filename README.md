# Azure network troubleshooting lab

ARM template for NextWork's **Part 9: Troubleshoot Azure Networks** project.

It deploys an isolated lab into one resource group:

- `nw-troubleshooting-vnet` (`10.90.0.0/16`) with `source-subnet` (`10.90.1.0/24`) and `target-subnet` (`10.90.2.0/24`)
- `nw-source-vm` (`10.90.1.4`) and `nw-target-vm` (`10.90.2.4`), Ubuntu 24.04 on `Standard_D2s_v7`, with no public IPs
- `nw-source-nsg`, `nw-target-nsg` and an empty route table `nw-source-rt`
- The Network Watcher Agent extension on `nw-source-vm`
- Private DNS zone `nextwork.internal` linked to the network, with `target` pointing to `10.90.2.4`

[![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FNik-1019%2Fazure-network-troubleshooting-lab%2Fmain%2Fazuredeploy.json)

The two VMs cost about $0.25 an hour together in Central US. Delete the resource group when you finish.
