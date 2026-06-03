# Security Controls

## Overview

This file explains the main security controls used in the network security case study.

The aim of these controls is to protect internal users, sensitive departments, public-facing servers and remote access.

## Firewall

A firewall is used to control network traffic between the internet, internal network and DMZ.

The firewall should:

- block unwanted internet traffic
- allow only required services
- protect internal users from direct internet access
- control traffic between the DMZ and internal network
- reduce the risk of unauthorised access

## DMZ

The DMZ is used for public-facing services, such as a web server.

The DMZ improves security because public servers are separated from the private internal network.

If the web server is attacked, the attacker should not have direct access to finance, sales or management systems.

## VLAN Segmentation

VLANs separate different departments and services.

This helps protect the network because each department is placed in its own area.

For example:

- finance users are separated from sales users
- guest users are separated from business systems
- DMZ servers are separated from internal users

## NAT

NAT allows internal private IP addresses to access the internet using a public IP address.

This improves security because private IP addresses are not directly exposed to the internet.

## VPN

A VPN can be used for secure remote access.

Remote users should connect through the VPN before accessing internal company resources.

This helps protect data because the connection can be encrypted and controlled.

## Access Control

Access control should be used to make sure users only access the systems they need for their role.

For example:

- finance users should access finance systems
- sales users should access sales systems
- guest users should only access the internet
- admin access should be limited to authorised staff

## Security Monitoring

The network should be monitored for suspicious activity.

Monitoring can help detect:

- unusual login attempts
- unexpected traffic
- malware activity
- failed access attempts
- possible attacks against the DMZ server

## Backups

Important systems and data should be backed up regularly.

Backups help the organisation recover if there is ransomware, hardware failure, accidental deletion or data corruption.

## Patch Management

Network devices, servers and computers should be updated regularly.

Patching helps fix security weaknesses before attackers can exploit them.

## Summary

The security controls in this design help protect the organisation by separating systems, controlling traffic, reducing unauthorised access and supporting safer remote access.