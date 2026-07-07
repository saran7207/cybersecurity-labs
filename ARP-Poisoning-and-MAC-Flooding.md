# L2 MAC Flooding and ARP Poisoning
## Overview
The lab demonstrated how attackers can position themselves as a man-in-the-middle on a local network using L2 attacks. By using both MAC flooding and ARP poisoning, traffic between two hosts (Alice and Bob) was done through the attacker's machine (Eve). Once in the middle, I was able to sniff packets and even tamper with the commands to extract sensitive information. 
## Environment Setup
- Three virtual machines: Alice(client), Bob(Web Server), Eve(compromised machine, dual homed, persistence setup).
- All connected to the same LAN segment.
- Ettercap was installed on Eve to perform sniffing, ARP poisoning, and packet modification.
- Netcat was available for testing revershe shell payloads, though in my case i did not need it.
### Network Diagram
<img width="609" height="425" alt="89354b71624743bf90f8c592dbe94c60" src="https://github.com/user-attachments/assets/9dd447fa-6c77-4990-a722-50e7d74c26f3"/>

## Concepts Learned
- How MAC flooding can disrupt a switch's CAM table and force traffic to broadcast.
- How ARP poisoning tricks hosts into sending traffic through the attacker.
- The difference between passive sniffing (observing traffic) and active modification (changing packets).
- How filters in Ettercap can be written, compiled, and applied to alter commands in transit.
- The distinction between simple command replacement and more advanced payloads.

## Attack Chain
### 1. Passive Sniffing
I first used Ettercap to sniff traffic between Alice and Bob. This showed me how packets could be captured without altering them.
### 2. MAC Flooding
By flooding the switch with fake MAC addresses, the CAM table was overwhelmed. I did this with the help of a tool called Macof. This caused the switch to broadcast traffic, making it easier to intercept using tcpdump tool.
### 3. ARP Poisoning
I then poisoned Alice and Bob's ARP tables so they believed Eve's MAC address was the other host. This forced their traffic through Eve, establishing a man-in-the-middle position.

<img width="466" height="356" alt="8f4ed91caf004cad9a3ac287527ac418" src="https://github.com/user-attachments/assets/3b15d416-661a-42bd-b2a8-c71bff807586" />

### 4. Packet Modification
Finally, i wrote an Ettercap filter to replace Alice's whoami command with cat root.txt to find the flag. When alice typed whoami, Bob's server actually executed the altered command cat root.txt. The output was sent back to Alice, and I was able to see when i was sniffing.

## Tools Used
- Ettercap: for sniffing, ARP poisoning, and packet modification
- Etterfilter: to compile .ecf source files into .ef binary filters.
- Netcat: tested as a listener for reverse shell payloads, though not required for my successful flag capture
### Other tools used for learning purposes
- tcpdump: to intercept the packets that pass through Eve.
- Wireshark: used for analyzing the packets intercepted using tcpdump.

- macof: flooding the switch with fake MAC addresses was done using this tool.

## Key Takeaways
- Man-in-the-middle attacks at Layer 2 are powerful because they give attackers visibility and control over traffic.
- Packet modification can escalate from simple modification to full exploitation depending on the payload used.
- Even without reverse shells, sensitive data can be extracted by carefully altering commands.
- Proper network segmentation, switch security features, and ARP inspection are critical defenses against these attacks.

## References
- Lab environment provided by TryHackMe -> https://tryhackme.com/room/layer2?utm_campaign=social_share&utm_medium=social&utm_content=share-completed-room&utm_source=copy&sharerId=68e3b56bacf0a491672c2c58
