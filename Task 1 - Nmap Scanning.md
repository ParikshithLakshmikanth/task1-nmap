## Project Objective

The goal of this task was to perform a basic network scan using Nmap to identify active hosts, open ports, and running services within a local virtualized environment. This exercise demonstrates the fundamentals of network reconnaissance and service identification.
## Environment

- **Operating System:** Kali Linux (Running on VMware Workstation Pro 16.2)
- **Target IP:** `192.168.203.2` (VMware Virtual Gateway)
- **Scanning Tool:** Nmap v7.99
## Methodology

The scan was performed using the following command:
```
nmap -sV -T4 -oN nmap_scan_results.txt 192.168.203.2
```
- **-sV:** Probes open ports to determine service and version information.
- **-T4:** Sets the timing template to "Aggressive" to accelerate the scanning process.
- **-oN:** Redirects the output into a normal text file named `nmap_scan_results.txt` for documentation.
## Scan Results

| **Port** | **Protocol** | **State** | **Service**              | **Significance**                                                                                                                                                      |
| -------- | ------------ | --------- | ------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **53**   | TCP          | Open      | Domain Name System (DNS) | This port is used for DNS queries. In a VMware environment, the gateway at `.2` often acts as a DNS forwarder to allow the guest VM to resolve internet domain names. |

## Security Analysis & Significance

- **Port 53 (DNS):** The presence of an open DNS port is standard for a network gateway. However, from a security perspective, DNS can be a target for "DNS Spoofing" or "Cache Poisoning" if the service is not properly secured.

- **tcpwrapped:** The scan returned `tcpwrapped` for the service version. This indicates that the three-way handshake was completed, but the connection was immediately closed by the application or a firewall. This is a common security measure to prevent deep service probing.

## Screenshot

![alt text](image.png)