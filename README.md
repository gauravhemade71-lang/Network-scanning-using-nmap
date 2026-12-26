# Network-scanning-using-nmap

## Introduction
- Nmap stands for Network Mapper. It is an open-source network scanning tool used for network discovery and security auditing.
  
## Aim
- To perform network scanning using Nmap and identify active hosts, open ports and running services in a computer network.

## Objectives
- To understand the basics of network scanning.
- To learn how to use Nmap.
- To identify active devices on a network.
- To find open and closed ports.
- To identify running services and their versions.

## Requirements

## Hardware Requirements:
- Laptop
- Minimum 4 GB RAM
- Internet or Local Network

## Software Requirements:
- Kali Linux
- Nmap Tool
- VirtualBox (Optional)
## Practical: Network Scanning Using Nmap 
## Host Discovery
- Host Discovery is a process of identifying active devices (computers, laptops, servers) connected to a network.
It helps network administrators find which devices are currently available and responding.

## Step 1: Confirm basic connectivity (ping)
- Ping is a network command used to check whether one device can communicate with another device over a network. It sends ICMP Echo Request packets and receives Echo Reply packets.
# Command: ping 192.168.56.101
Output:
<img width="960" height="1280" alt="ping" src="https://github.com/user-attachments/assets/943a801a-1079-4020-a8db-a4564205f20d" />

Steps:
1. Start Kali Linux in VMware.
2. Open the Terminal.
3. Type the ping command.
4. Press Enter.
5. Wait for four packets to be sent.
6. Check whether replies are received from the target.
7. Observe the packet loss and response time.

## Step 2: Sweep the subnet with Nmap (-sn)
Subnet sweeping is a process of identifying active devices connected to a particular network using Nmap.
# Commnad: sudo nmap -sn 192.168.56.101

# Output:
<img width="2565" height="846" alt="sudo nmap -sn" src="https://github.com/user-attachments/assets/f38fa1b7-10f3-478a-92f9-37755e613722" />

Steps

1. Start Kali Linux in VMware.
2. Open the Terminal.
3. Enter the Nmap command.
4. Press Enter.
5. Wait for the scanning process to complete.
6. Observe the scan results.
7. Identify the active IP addresses.

## Port Scanning Techniques
- This section covers five core scan types, each sending a different combination of TCP flags (or no flags, for UDP) and drawing a conclusion from how the target responds. All scans below were run from Kali Linux against Metasploitable 2 on an isolated lab network.

# 1. TCP Connect Scan (-sT)
What it does: Completes the full TCP three-way handshake (SYN → SYN-ACK → ACK) for every port. This is the only scan type that doesn't need raw socket access, so it works without root/sudo — but it's the easiest to detect, since the full connection is logged by the target's OS and most applications.
## Command: sudo nmap -sT 192.168.56.101
<img width="2635" height="2155" alt="TCP Connect Scan" src="https://github.com/user-attachments/assets/1ff4c2df-90a0-4ef4-952a-390f13c74c56" />

Steps
1. Start Kali Linux in VMware.
2. Open the Terminal.
3. Make sure Metasploitable 2 is running.
4. Enter the Nmap command.
5. Press Enter.
6. Wait for the scan to complete.
7. Observe the scan results.
8. Identify open, closed and filtered ports.

# 2. SYN Scan (-sS)
What it does: Also called a "half-open" scan. Sends only the SYN packet; if SYN-ACK comes back, Nmap immediately sends an RST instead of completing the handshake. No full connection is ever established, so it's faster and leaves a lighter footprint in most logs. Requires root/sudo for raw packet crafting.

## Command: sudo nmap -sS 192.168.56.101

# Output 
<img width="3021" height="2045" alt="sudo nmap -sS" src="https://github.com/user-attachments/assets/c7a41434-439a-4b17-9579-1385a7133a76" />

Steps
1. Start Kali Linux in VMware.
2. Start Metasploitable 2.
3. Open the Kali Linux Terminal.
4. Enter the command in Terminal.
5. Press Enter.
6. Wait for the scan to complete.
7. Observe the port information.
8. Note the port states shown in the results.

# 3. UDP Scan (-sU)
What it does: UDP has no handshake, so Nmap can't confirm "open" the way it does with TCP. It sends a UDP packet; if it gets an ICMP "port unreachable" message back, the port is closed. If there's no response at all, Nmap reports open|filtered — it genuinely can't tell whether the port is open or a firewall is silently dropping the probe. This makes UDP scanning inherently slower and less certain than TCP scanning.

## Command:sudo nmap -sU -p 53 192.168.56.101

# Output
<img width="2716" height="856" alt="sudo nmap -sU -p" src="https://github.com/user-attachments/assets/263ed203-696a-4982-b3c4-9c34083a53bd" />

Steps
1. Start Kali Linux in VMware.
2. Start Metasploitable 2.
3. Open Kali Linux Terminal.
4. Enter the UDP scan command.
5. Press Enter.
6. Wait for the scan to complete.
7. Observe the UDP port states.
8. Record the results.

# 4. FIN Scan (-sF)
What it does: Sends a packet with only the FIN flag set, which is a packet that shouldn't arrive outside of an existing connection. Per the TCP spec, a closed port should respond with RST, while an open port should silently ignore it. This behavior can sometimes slip past simple firewalls or packet filters that only look for SYN packets.

## Command: sudo nmap -sF 192.168.56.101

Output:

<img width="3001" height="857" alt="FIN Scan (`-sF`)" src="https://github.com/user-attachments/assets/6eb9d596-3462-471f-822c-4e26c40d1f60" />

Steps
1. Start Kali Linux in VMware.
2. Start Metasploitable 2.
3. Open Kali Linux Terminal.
4. Enter the FIN Scan command.
5. Press Enter.
6. Wait for the scan to complete.
7. Observe the port states.
8. Record the scan results.

# 5. Xmas Scan (-sX)
What it does: Sends a packet with FIN, PSH, and URG flags all set at once — lighting up the packet like a "Christmas tree," which gives the scan its name. Like the FIN scan, it relies on closed ports sending RST and open ports staying silent, so it has the same Windows-related reliability caveat.

## Command: sudo nmap -sX 192.168.56.101

Output:

<img width="3213" height="787" alt="Xmas Scan (-sX)" src="https://github.com/user-attachments/assets/f20f6aac-5bc1-4ae7-8483-604df0d4ec0d" />

Steps
1. Start Kali Linux.
2. Open Terminal.
3. Enter the Nmap command.
4. Enter the sudo password if requested.
5. Press Enter.
6. Wait for the scan to complete.
7. Observe the scan results.
8. Record the port status.




