# Exercise 03: DNS and Network Connectivity Troubleshooting

## Project Overview

In this exercise, I used Windows Command Prompt and PowerShell to check DNS resolution and network connectivity.

The aim was to understand how a computer finds a website using its domain name and how to check whether it can connect to that website.

## 1. Network Configuration

**Command used:** `ipconfig /all`

I used this command to view the computer's network configuration, including its IP address, network adapter and DNS information.

## 2. DNS Lookup

**Command used:** `nslookup tryhackme.com`

**Results:**
- DNS server displayed: Unknown
- DNS server address: `fe80::e2c:54ff:fe15:c499`
- Resolved IP addresses:
  - `64.239.123.129`
  - `64.239.109.129`

**Finding:** The domain name was successfully resolved into IP addresses. The DNS server name displayed as Unknown, but the lookup still worked.

## 3. IP Connectivity Test

**Command used:** `ping 8.8.8.8`

**Results:**
- Packets sent: 4
- Packets received: 4
- Packet loss: 0%
- Average response time: 25 ms

**Finding:** The computer successfully communicated with the IP address.

## 4. Domain Connectivity Test

**Command used:** `ping tryhackme.com`

**Results:**
- Resolved IP address: `64.239.123.65`
- Packets sent: 4
- Packets received: 4
- Packet loss: 0%
- Average response time: 60 ms

**Finding:** The computer successfully resolved the domain name and received replies from the destination.

## 5. HTTPS Connectivity Test

**Command used:** `Test-NetConnection tryhackme.com -Port 443`

**Results:**
- Remote address: `64.239.109.129`
- Remote port: `443`
- Network interface: Wi-Fi
- Source IP address: `192.168.8.103`
- TCP test succeeded: True

**Finding:** The computer successfully connected to the website using port 443 (HTTPS).

## 6. Overall Findings

The tests showed that:

- DNS resolution was working.
- The computer could communicate with an external IP address.
- The computer could reach a website using its domain name.
- The HTTPS connection was successful.

No DNS or network connectivity fault was identified during this investigation.

## 7. What I Learned

During this exercise, I learned how to:

- View network settings using `ipconfig /all`.
- Check DNS resolution using `nslookup`.
- Test IP connectivity using `ping`.
- Test domain connectivity using `ping`.
- Check HTTPS connectivity using `Test-NetConnection`.

## 8. Evidence

Screenshots showing the commands and their results are saved in the evidence folder.

| Screenshot | Description |
|---|---|
| [01-Network-Configuration.png](evidence/01-Network-Configuration.png) | Network configuration |
| [02-DNS-Lookup.png](evidence/02-DNS-Lookup.png) | DNS lookup results |
| [03-Ping-IP-Connectivity.png](evidence/03-Ping-IP-Connectivity.png) | IP connectivity test |
| [04-Ping-Domain-Connectivity.png](evidence/04-Ping-Domain-Connectivity.png) | Domain connectivity test |
| [05-HTTPS-Connectivity.png](evidence/05-HTTPS-Connectivity.png) | HTTPS connectivity test |
