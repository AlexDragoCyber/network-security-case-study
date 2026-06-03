# Network Diagram Description

## Overview

The network diagram represents a small business network designed with security in mind.

The design separates users, departments and public-facing services into different network areas. This helps reduce risk and makes the network easier to manage.

## Main Components

The diagram includes:

- Internet connection
- Firewall
- Internal network
- Finance network
- Sales network
- DMZ network
- Web server
- Guest network
- Remote access VPN concept

## Firewall Placement

The firewall is placed between the internet and the internal network.

This is important because the firewall acts as the main security control for traffic entering and leaving the organisation.

## Department Separation

Finance and sales are separated into different network areas.

This improves security because users should only access the systems required for their role.

## DMZ Placement

The DMZ contains the public-facing web server.

This is useful because the web server can be accessed where needed, but it is separated from private internal systems.

## Guest Network

The guest network is separated from business systems.

This reduces the risk of visitors or unmanaged devices accessing sensitive company resources.

## Security Purpose

The main purpose of the design is to:

- control traffic with a firewall
- separate departments using VLANs
- protect sensitive systems
- isolate public-facing servers in a DMZ
- reduce the spread of attacks
- support safer remote access through VPN

## Summary

The network diagram shows a simple but secure structure for a small organisation. It uses traditional network security principles such as segmentation, firewall control, NAT and DMZ separation.