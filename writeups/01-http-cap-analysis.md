# HTTP traffic analysis: web page with an embedded ad

### Objective
Determine what traffic a client generated while loading one web page, which hosts it contacted, and whether anything looked suspicious.

### Data source
Wireshark sample capture `http.cap`(https://wiki.wireshark.org/uploads/27707187aeb30df68e70c8fb9d614981/http.cap) .

### Tools 
Wireshark, using Protocol Hierarchy, Conversations, the http.request filter with Host as a column, and Follow TCP Stream.

### Method
1. Checked Protocol Hierarchy and Conversations to see which hosts and protocols were present.
2. Filtered http.request and added the Host column to find which sites were requested.
3. Matched each DNS answer to its TCP connection by IP and port.
4. Followed the TCP streams to read the requests and responses.

### Summary 
The client 145.254.160.237 loaded a web page from ```www.ethereal.com``` (The main site) and also contacted pagead2.googlesyndication.com (a second host), using DNS and two TCP connections.

### Timeline
1. The client sent a DNS query over UDP to 145.253.2.203 asking for ip address of pagead2.googlesyndication.com . The response gave the IP 216.239.59.99.
2. The client opened a TCP connection (port 3372) to 65.208.228.223 on port 80 and sent ```GET /download.html``` with Host: ```www.ethereal.com```. The server replied 200 OK, content type text/html.
3. The client opened a second TCP connection (port 3371) to 216.239.59.99 (port 80) with Host: pagead2.googlesyndication.com and requested ```GET /pagead/ads?client=ca-pub 2309191948673629&random=1084443430285&lmt=1082467020&format=468x60_as&output=html&url=http%3A%2F%2Fwww.ethereal.com%2Fdownload.html&color_bg=FFFFFF&color_text=333333&color_link=000000&color_url=666633&co.```

### Findings 
- 34 packets were exchanged with main server and 7 with ad server. 2 UDP packets were exchanged for DNS lookup All web traffic was unencrypted HTTP (95.3% TCP, 4.7% UDP for the DNS exchange), so the page content was readable in Follow TCP Stream.
  - TCP packets: 34 + 7 = 41
  - UDP(DNS) packets: 2
  - Total Packets:43
- Only one DNS lookup was done which was for google ad that was embedded means for www.ethereal.com DNS lookup was already done before packet capturing started.

### Conclusion
The page contained an embedded Google ad, so the browser made a second request to a third-party ad server in parallel. The ad request included the referring page URL, showing that third parties can see which pages a user visits when content is served over unencrypted HTTP. Nothing in this capture looks malicious: the destination is a known ad domain, the ports are standard, and the pattern matches a normal page load.

### Limitations
Could not see the main site DNS lookup and didn't inspect ad's response content.

