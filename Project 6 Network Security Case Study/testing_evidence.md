# Testing Evidence

## Overview

This file records the testing evidence for the network security case study.

Testing is important because it proves that the network design works and that the security controls are functioning as expected.

## Evidence Screenshots

| Test Area | Screenshot File | What It Proves |
|---|---|---|
| Firewall rules | `screenshots/firewall_rules_screenshot.png` | Shows firewall or access-list rules controlling traffic |
| NAT configuration | `screenshots/nat_configuration_screenshot.png` | Shows NAT rules used for internal devices to access external networks |
| DMZ server test | `screenshots/dmz_server_ping_test.png` | Shows that the DMZ server can be reached where access is allowed |
| Blocked access test | `screenshots/blocked_access_test.png` | Shows that restricted network access is blocked |

## Firewall Testing

The firewall rules were checked to confirm that traffic is controlled between the internal network, DMZ and outside network.

This supports the security design because the firewall should only allow required traffic and block unnecessary or unsafe communication.

## NAT Testing

NAT configuration was checked to confirm that private internal IP addresses can be translated for external access.

This helps protect internal network addresses because they are not directly exposed to the outside network.

## DMZ Testing

The DMZ server test was completed to confirm that the public-facing server can be reached where required.

This supports the network design because the DMZ allows public services to be separated from the internal business network.

## Blocked Access Testing

A blocked access test was included to show that restricted traffic is not allowed.

This is important because guest or unauthorised users should not be able to access sensitive areas such as the finance network.

## VPN Testing

VPN testing is included as a planned future improvement.

The current case study explains the VPN concept, but VPN configuration evidence has not yet been added. In a real organisation, VPN testing would confirm that remote users can connect securely before accessing internal resources.

## Summary

The testing evidence shows that the network design includes practical security checks. The screenshots support the case study by proving that firewall rules, NAT, DMZ access and blocked access have been considered and tested.