# Network Design

## Overview

This network design is based on a small business scenario where the organisation needs a secure and organised network.

The design separates different parts of the business into different network areas. This helps improve security, control access and reduce the impact of cyber attacks.

## Network Areas

The network includes the following areas:

1. Internal user network
2. Finance department network
3. Sales department network
4. DMZ server area
5. Firewall
6. Internet connection
7. VPN concept for remote access

## Internal Network

The internal network is used by normal staff devices such as desktop computers and laptops.

This area should be protected from direct internet access by using a firewall and NAT. Users should only access the internet through controlled network rules.

## Finance Network

The finance network is separated because it may contain sensitive business information such as payment records, invoices and financial documents.

Separating finance users into their own VLAN helps reduce the risk of unauthorised access from other departments.

## Sales Network

The sales network is used by staff who work with customer communication, quotes and business enquiries.

This department is separated from finance to reduce unnecessary access between departments.

## DMZ Network

The DMZ is used for public-facing services, such as a web server.

A DMZ is useful because it separates public services from the internal business network. If the DMZ server is attacked, the firewall can reduce the chance of attackers reaching internal users or sensitive systems.

## Firewall

The firewall controls traffic between:

- Internet and internal network
- Internet and DMZ
- Internal network and DMZ
- Different departments

The firewall should block unnecessary traffic and only allow required services.

## NAT

NAT allows internal devices to access the internet using a public IP address.

This helps hide private internal IP addresses from the public internet.

## VPN Concept

A VPN can be used for secure remote access.

Remote users should connect through a VPN before accessing internal company resources. This improves security because the connection can be encrypted and controlled.

## Security Benefits of the Design

This design improves security by:

- Separating departments using VLANs
- Protecting internal users with a firewall
- Placing public services inside a DMZ
- Hiding private IP addresses with NAT
- Supporting secure remote access using VPN
- Reducing the impact of attacks through network segmentation

## Summary

The design gives the organisation a more secure network structure. It separates important systems, controls access and creates a safer way for users and services to communicate.