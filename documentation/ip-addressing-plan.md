# IP Addressing Plan

## 1. Overview

This document describes the IP addressing scheme used in the BGP Internet Routing Lab.

The network consists of three Autonomous Systems (AS):

- AS65001 – Enterprise Network
- AS65002 – Vodacom ISP
- AS65003 – TTCL ISP

Point-to-point router links use /30 subnets, while LAN networks use /24 subnets.

## 2. Enterprise Network – AS65001

| Router | Interface | IP Address | Connection |
|---|---|---|---|
| R1 | G0/0 | 10.0.0.1/30 | R2 |
| R1 | G0/1 | 10.0.0.9/30 | R3 |
| R1 | G0/2 | 10.0.0.41/30 | R4 |
| R1 | G0/3 | 192.168.10.1/24 | Enterprise LAN |
| R2 | G0/0 | 10.0.0.2/30 | R1 |
| R2 | G0/1 | 10.0.0.5/30 | R3 |
| R2 | G0/2 | 192.168.20.1/24 | Enterprise LAN |
| R3 | G0/0 | 10.0.0.10/30 | R1 |
| R3 | G0/1 | 10.0.0.6/30 | R2 |
| R3 | G0/2 | 10.0.0.13/30 | R10 |
| R3 | G0/3 | 10.0.0.45/30 | R7 |
| R3 | G0/4 | 192.168.30.1/24 | Enterprise LAN |
| R10 | G0/0 | 10.0.0.14/30 | R3 |
| R10 | G0/1 | 192.168.40.1/24 | Enterprise LAN |

## 3. Vodacom Network – AS65002

| Router | Interface | IP Address | Connection |
|---|---|---|---|
| R4 | G0/0 | 10.0.0.17/30 | R5 |
| R4 | G0/1 | 10.0.0.25/30 | R6 |
| R4 | G0/2 | 10.0.0.42/30 | R1 |
| R4 | G0/3 | 172.16.10.1/24 | Vodacom LAN |
| R4 | Loopback0 | 203.0.113.1/24 | Test Prefix |
| R5 | G0/0 | 10.0.0.18/30 | R4 |
| R5 | G0/1 | 10.0.0.21/30 | R6 |
| R6 | G0/0 | 10.0.0.26/30 | R4 |
| R6 | G0/1 | 10.0.0.22/30 | R5 |
| R6 | G0/2 | 10.0.0.49/30 | R9 |

## 4. TTCL Network – AS65003

| Router | Interface | IP Address | Connection |
|---|---|---|---|
| R7 | G0/0 | 10.0.0.37/30 | R9 |
| R7 | G0/1 | 10.0.0.29/30 | R8 |
| R7 | G0/2 | 10.0.0.46/30 | R3 |
| R7 | G0/3 | 172.17.10.1/24 | TTCL LAN |
| R7 | Loopback0 | 203.0.113.2/24 | Test Prefix |
| R8 | G0/0 | 10.0.0.30/30 | R7 |
| R8 | G0/1 | 10.0.0.33/30 | R9 |
| R9 | G0/0 | 10.0.0.38/30 | R7 |
| R9 | G0/1 | 10.0.0.34/30 | R8 |
| R9 | G0/2 | 10.0.0.50/30 | R6 |


### 4.1 Shared Test Prefix

Both Vodacom router R4 and TTCL router R7 use Loopback0 addresses within `203.0.113.0/24`.

This intentional duplicate prefix origination allows the lab to demonstrate how BGP learns the same destination prefix through multiple ISP paths and selects a preferred route based on BGP attributes and routing policies.

## 5. Point-to-Point Networks

| Network | Connected Routers |
|---|---|
| 10.0.0.0/30 | R1 – R2 |
| 10.0.0.4/30 | R2 – R3 |
| 10.0.0.8/30 | R1 – R3 |
| 10.0.0.12/30 | R3 – R10 |
| 10.0.0.16/30 | R4 – R5 |
| 10.0.0.20/30 | R5 – R6 |
| 10.0.0.24/30 | R4 – R6 |
| 10.0.0.28/30 | R7 – R8 |
| 10.0.0.32/30 | R8 – R9 |
| 10.0.0.36/30 | R7 – R9 |
| 10.0.0.40/30 | R1 – R4 |
| 10.0.0.44/30 | R3 – R7 |
| 10.0.0.48/30 | R6 – R9 |

## 6. LAN Networks

| Network | Router | Purpose |
|---|---|---|
| 192.168.10.0/24 | R1 | Enterprise LAN |
| 192.168.20.0/24 | R2 | Enterprise LAN |
| 192.168.30.0/24 | R3 | Enterprise LAN |
| 192.168.40.0/24 | R10 | Enterprise LAN |
| 172.16.10.0/24 | R4 | Vodacom LAN |
| 172.17.10.0/24 | R7 | TTCL LAN |
