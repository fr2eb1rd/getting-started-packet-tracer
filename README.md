# Small Business Network Lab

A simple small business network built in Cisco Packet Tracer, with the office and a server on separate VLANs.

## Topology
![Network topology](topology.png)

## Devices
- 1 router (2911), 1 switch (2960), 2 office PCs, 1 server

## IP plan
- Office VLAN 10: 192.168.10.0/24, gateway 192.168.10.1
- Servers VLAN 20: 192.168.20.0/24, gateway 192.168.20.1

## What it shows
- VLANs and access ports on the switch
- Trunk link to the router
- Inter-VLAN routing with router subinterfaces
- Ping tests between the office and the server

## Files
- `small-business-network.pkt`: the Packet Tracer lab file. Open it with Cisco Packet Tracer.
- `small-business-network.bak`: a backup copy of the lab.
- `topology.png`: a picture of the network topology.
- `Small Business Network Lab Guide.pdf`: a step by step guide to building the lab from scratch.
- `README.md`: this overview.
- `LICENSE`: the MIT license.
