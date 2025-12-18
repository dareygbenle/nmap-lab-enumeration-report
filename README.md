# Nmap Lab Enumeration Report

## Overview
This repository documents network enumeration performed in a private lab environment using Nmap to identify exposed services and assess security posture.

## Scope
- Target A: 192.168.1.209 (vulnerable lab host)
- Target B: 192.168.1.208 (hardened baseline host)

## Tools Used
- Nmap (NSE scripts)

## Summary of Findings
### 192.168.1.209
- Multiple exposed services including FTP, SSH, Telnet, HTTP, SMB, MySQL, VNC, and X11
- Presence of legacy and insecure protocols
- Risk Level: **High**

### 192.168.1.208
- No open TCP ports detected
- Risk Level: **Low**

## Disclaimer
All activities were conducted in authorized lab environments for educational purposes only.
