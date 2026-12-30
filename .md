# Wireshark Network Traffic Analysis Lab

## Investigation Report

### 1. Project Overview

The purpose of this project was to capture and analyze network traffic using Wireshark to better understand how devices communicate over a network. I focused on analyzing four network protocols: DNS, TCP, TLS, and ICMP.

During the project, I examined individual packets, looked at how devices exchange information, and learned how different network requests and responses work. Approximately 72,000 packets were captured while visiting various websites.

### 2. Tools and Environment

The following tools and technologies were used:

- **Wireshark:** Used to capture and analyze network traffic.
- **Windows Command Prompt:** Used to generate network traffic through ping commands.
- **Wi-Fi Network:** Used as the network connection during packet capture.
- **Web Browser:** Used to generate website traffic for analysis.

### 3. DNS Traffic Analysis

DNS (Domain Name System) translates domain names into IP addresses, allowing computers to communicate with websites and other network services.

Using Wireshark's `dns` display filter, I examined DNS queries and responses.

I looked at DNS queries to identify requested domain names and record types. I also examined DNS responses to see how DNS servers return information requested by clients.

One DNS query I observed involved the domain `match.sharethrough.com`. This showed me that visiting websites can generate background DNS requests in addition to requests for the websites being visited.

### 4. TCP Traffic Analysis

TCP (Transmission Control Protocol) establishes reliable connections between devices before they exchange data.

I used Wireshark to examine the TCP three-way handshake, which consists of three steps:

1. **SYN:** The client sends a request to establish a connection.
2. **SYN-ACK:** The server acknowledges the request and responds.
3. **ACK:** The client acknowledges the server's response, completing the handshake.

I identified these three packet types within the same TCP connection and examined their source and destination addresses, port numbers, and TCP flags.

This helped me understand how devices establish connections before exchanging information.

### 5. TLS Traffic Analysis

TLS (Transport Layer Security) helps protect information exchanged between clients and servers by encrypting network communications.

Using Wireshark's `tls` display filter, I examined TLS Client Hello packets.

I looked at several parts of the Client Hello message, including:

- Handshake Type
- Server Name Indication (SNI)
- Cipher Suites
- Supported Versions

Examining these fields helped me understand how a client begins establishing a secure connection and how encryption settings are negotiated.

### 6. ICMP Traffic Analysis

ICMP (Internet Control Message Protocol) is commonly used for network diagnostics and troubleshooting.

I used Windows Command Prompt to run the following command:

`ping -4 google.com`

This sent ICMP Echo Requests to Google's servers and received Echo Replies.

I then applied Wireshark's `icmp` display filter to find the corresponding request and response packets. I also examined the packet details to become more familiar with how ICMP messages appear in network traffic.

This exercise helped me understand how ping tests network reachability and how devices exchange diagnostic messages.

### 7. Conclusion

Through this project, I gained hands-on experience capturing and analyzing network traffic using Wireshark. I learned how to examine DNS queries and responses, identify TCP handshakes, inspect TLS Client Hello packets, and analyze ICMP requests and replies.

I also gained experience using Wireshark display filters, examining packet details, and identifying information such as IP addresses, port numbers, and protocol flags.

Overall, this project helped strengthen my foundational networking knowledge and gave me practical experience with a tool commonly used in network troubleshooting and cybersecurity.
