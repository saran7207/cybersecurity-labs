# Fiesta Exploit Kit - PCAP Traffic Analysis

## Overview
Fiesta Exploit Kit is a browser-based exploit framework used to deliver malware via 
drive-by downloads. It checks browser or plug-in versions and figures out which exploit
works for the identified vulnerability.

The PCAP file captures traffic between the infected host and the external servers, 
showing the exploit chain. The file was obtained from Malware-Traffic-Analysis.net (https://www.malware-traffic-analysis.net/index.html)
as a training exercise capturing real-world malware traffic from 2014.

Objective: Identify infection indicators, external communications, and reconstruct 
the attack chain.

## Tools Used
- Wireshark - for opening and filtering the PCAP file to analyze network traffic
  
## Analysis Methodology
I first looked at the total number and protocol of the captured packets to determine
how big the attack was. 
- Packets captured: 336
- Protocols of packets: TCP and HTTP

Later used http display filter to analyse the GET and POST method packets to see what was
requested and sent. I was able to find the infected host by looking at the source
IP address since only one IP was requesting files from three different servers and also it was an outbound request.
Along with this information I found the external IP's:
<img width="959" height="548" alt="image" src="https://github.com/user-attachments/assets/1a696bdc-17e1-41d7-ba36-6a1c3fdc677a" />

## Findings
### Infected Host
- Infected Host: 192.168.1.106
<img width="959" height="201" alt="image" src="https://github.com/user-attachments/assets/e8eb4de1-5421-4c51-b589-a7a788001f05" />

### External IP's Contacted
- External IPs:
  * 173.193.190.151: served the malicious HTML landing page
  * 190.123.47.198: served the JS fingerprinting code
  * 64.202.116.125: delivered the exploit payloads (jumbled GET requests)
<img width="959" height="199" alt="image" src="https://github.com/user-attachments/assets/0a883b80-72c3-40ad-b7ad-cfc7e8c436a4" />

### Attack Chain Reconstruction
- Attack Chain: The user visited a legit but compromised website. The site contained
injected code that silently redirects the user's browser. The user arrives at the
Fiesta Exploit Kit's landing page. This page deploys an JS script to silently scan the
victim's computer for vulnerable software such as browser used, OS, plugins like Java,
Adobe Flash, etc. Once it's identified, Fiesta serves the specific exploit designed
to trigger that vulnerability. The payload silently executes in the background and the system is compromised.
<img width="950" height="536" alt="image" src="https://github.com/user-attachments/assets/5895df19-1ea2-4043-8eb8-aee512f0b196" />

## Key Takeaways
- Fiesta EK leverages browser/plugin vulnerabilities for silent infection.
- Regular updates for browsers, plugins and even the OS are required which can reduce the attack surface.
- Attackers split infrastructure across multiple servers for resilience - if one IP gets blacklisted, the others continue operating and makes attribution harder. 

## References
- Malware traffic analysis (https://www.malware-traffic-analysis.net/index.html)
- Zscaler blog (https://www.zscaler.com/blogs/security-research/fiesta-exploit-kit-live-infection)
