# NMAP OS Scan Analysis

### Objective
Analyzing a NMAP OS Scan to identify open and closed ports.

### Data source
Wireshark sample capture `NMAP-Capture`(https://wiki.wireshark.org/uploads/__moin_import__/attachments/SampleCaptures/NMap-Captures.zip) .

### Tools 
Wireshark, using Conversations, Endpoints and tcp.flags display filter

### Method
1. Checked Conversations > TCP to identify separate connections and size of packets.
2. Checked Endpoints TCP and used ```tcp.flags.syn == 1 && tcp.flags.ack == 0``` display filter to identify scanner probes  and number of different ports nmap tried.
3. Used ```tcp.flags.syn == 1 && tcp.flags.ack == 1``` display filter to identify open ports.
4. Used ```tcp.flags.reset == 1``` display filter to identify closed ports.


### Summary 
IP Address 192.168.100.103 sent about 2,000 SYN probes to about 1,000 ports out of which 2 ports were open, 12 were closed and approx 986 didn't reply back.


### Findings 
- Source IP: 192.168.100.103 opened approx 2000 different connections and sent 1 SYN packet to destination IP: 192.168.100.101.
- SYN packets were sent to approx 1000 different ports and multiple requests were also sent to ports and the ports which didn't reply back were retired.
- Only 2 ports i.e. port: 139 and port: 445 replied back with ACK means they were open for connection.
- 12 Ports sent back RST packet means they were closed.
- Approx 986 either didn't reply back or the request was dropped by the firewall.

### Conclusion
IP Address 192.168.100.103 sent about 2,000 SYN probes to about 1,000 ports out of which 2 ports sent back ACK packet that were open and 12 ports sent back RST packet means that port were closed and about 986 ports didn't reply back. The only open ports are 139 and 445, which are NetBIOS and SMB. That suggests the target is a Windows host exposing file sharing.

### Firewall rule to detect this type of scanning
If a single source IP SYN packets to N distinct ports on the same host within T time with few or no completed handshake. Then check first if source is known vulnerability scanner or internal asset and whether something connects to the open ports afterward. Based on the investigation make a firewall rule to block the ip address or escalate to higher level.
