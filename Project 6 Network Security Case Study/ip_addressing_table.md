# IP Addressing and VLAN Table

## Overview

This table shows the planned IP addressing and VLAN structure for the small business network.

The aim is to separate different departments and services into different network areas. This improves security, organisation and control.

## VLAN and IP Addressing Plan

| Network Area | VLAN ID | Network Address | Example Gateway | Purpose |
|---|---:|---|---|---|
| Management Network | 10 | 192.168.10.0/24 | 192.168.10.1 | Used for admin and management devices |
| Finance Network | 20 | 192.168.20.0/24 | 192.168.20.1 | Used by finance users and financial systems |
| Sales Network | 30 | 192.168.30.0/24 | 192.168.30.1 | Used by sales staff and customer communication systems |
| DMZ Network | 40 | 192.168.40.0/24 | 192.168.40.1 | Used for public-facing servers such as a web server |
| Guest Network | 50 | 192.168.50.0/24 | 192.168.50.1 | Used for visitors and non-business devices |

## Example Device IP Addresses

| Device | Network Area | Example IP Address |
|---|---|---|
| Admin PC | Management | 192.168.10.10 |
| Finance PC | Finance | 192.168.20.10 |
| Sales PC | Sales | 192.168.30.10 |
| Web Server | DMZ | 192.168.40.10 |
| Guest Laptop | Guest | 192.168.50.10 |

## Why VLANs Are Used

VLANs are used to separate the network into smaller sections.

This helps because finance users do not need direct access to sales devices, guest users should not access internal systems, and public-facing servers should be separated from private company devices.

## Security Benefits

Using VLANs and separate IP networks helps to:

- reduce unauthorised access between departments
- limit the spread of malware
- protect sensitive finance systems
- separate public servers from internal users
- make firewall rules easier to manage
- improve network organisation and troubleshooting

## Summary

The IP addressing plan supports a more secure network design by separating users, departments and services into controlled network areas.