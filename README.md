# Nmap Network Scanning Lab

## Overview
This project demonstrates basic network reconnaissance and service enumeration using Nmap in Kali Linux. The lab focused on identifying live hosts on a subnet, detecting open ports, and analyzing exposed services in a virtual lab environment.

## Tools Used
- Kali Linux
- Nmap
- VirtualBox
- Linux Terminal

## Objectives
- Verify Nmap installation
- Identify the Kali Linux IP address
- Perform host discovery on a subnet
- Enumerate open ports and services
- Analyze exposed services and attack surface

## Lab Steps

### 1. Verified Nmap Installation
Nmap was verified using:

```bash
nmap --version
```

### 2. Identified Local IP Address
The Kali Linux IP address was identified using:

```bash
ip a
```

### 3. Host Discovery Scan
A ping scan was performed to discover live hosts on the subnet:

```bash
nmap -sn 10.0.2.0/24
```

This scan identified active hosts on the virtual network.

### 4. Service and Version Detection
A service/version scan was performed against a discovered host:

```bash
nmap -sV 10.0.2.2
```

This scan identified open ports, running services, and possible service versions.

## Key Findings
- Discovered multiple live hosts on the subnet
- Identified open TCP ports
- Detected Windows-related services such as MSRPC and SMB
- Observed HTTP and SSL-related services
- Practiced basic service enumeration and attack surface identification

## Important Concepts Learned
- Host discovery
- Network enumeration
- Open ports
- Service detection
- Attack surface analysis
- Basic reconnaissance methodology

## Screenshots

### Host Discovery Scan
![Host Discovery](nmap-host-discovery.png)

### Service Version Scan
![Service Version Scan](nmap-service-version-scan.png)

## Skills Demonstrated
- Network Scanning
- Reconnaissance
- Port Scanning
- Service Enumeration
- Kali Linux Usage
- Cybersecurity Lab Documentation

## Resume Bullet
Performed network reconnaissance using Nmap in Kali Linux to identify live hosts, open ports, and running services in a virtual lab environment.
