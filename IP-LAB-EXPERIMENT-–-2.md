# 1) PING
 
**a)** Using ping on google.com and documenting the results based on the output received. [Finding the IP
address, Time to live value, and round-trip time value].

![image](https://github.com/NANDITHA90/-IP-LAB2/assets/85455463/be9477af-59f6-49d9-9e52-9d458188578e)

**b)** By default, ping will send 4 packets to check the details, here you must send 8 packets to
check the output over google.com.

Purpose of having many packets is advantageous. 

- Statistical Reliability: By sending multiple packets, we can calculate more reliable statistics, such as average round-trip time, packet loss rate, and standard deviation. With just a few packets, the results may have more possibility to get harmed (kind of risk) to fluctuations caused by temporary network issues.

- Packet Loss Detection: Sending more packets allows us to identify potential packet loss issues. If some packets are lost during the process, it can indicate network congestion or connectivity problems.

- Response Time Variability: The RTT (Round-Trip Time) values can vary from packet to packet due to network conditions. Collecting multiple RTT values helps us to understand the variability of response times.

- Path Diversity: In some situations, network traffic might be routed differently for different packets. By sending more packets, we can know if the paths taken by different packets show any significant differences.

- Network Fluctuations: Network conditions can change over time. By sending more packets, we can observe how the network performance evolves during the process of Ping command test.

**c)** Ping-ing your local host.

![image](https://github.com/NANDITHA90/-IP-LAB2/assets/85455463/7df150e7-132a-459b-a892-e55eccd1f2a8)

- It helps to perform a basic test of the computer's networking capabilities and to ensure that the TCP/IP stack is functioning correctly.

- Testing Network Stack: By pinging the local host, we are sending an ICMP (Internet Control Message Protocol) echo request packet to our own machine and waiting for the echo reply. This ensures that the networking stack is operational and capable of processing network packets.

- Verifying TCP/IP Configuration: Pinging the local host is a way to verify that the computer's IP address and TCP/IP configuration are perfectly set up. If we successfully ping the loopback address, that indicates that the network configuration is functioning as expected.

- Testing Network Interface: The loopback test confirms that the network interface (NIC or network adapter) is working correctly. If the loopback test fails, it could indicate an issue with the network adapter or its drivers.

- Isolation of Network Issues: Pinging the local host helps to isolate networking problems. If we successfully ping the loopback address but have issues pinging external hosts, it informs that the problem lies outside the local machine.

- Debugging and Troubleshooting: While troubleshooting network-related issues, pinging the local host can help to check basic connectivity. It allows us to ensure that the computer can communicate with itself and that network protocols are functioning as expected.


# 2) TRACERT
- Hop-by-Hop Route Visualization: Tracert visualizes the route taken by packets as they traverse the network from the source to the destination. The command displays a list of HOPS (Intermediate Routers) along the way and provides valuable information about round-trip times to each hop. This helps in diagnosing connectivity issues and understanding the network path.

- Round-Trip Time (RTT) Statistics: Tracert display the round-trip time (RTT) for each hop. RTT represents the time taken for an ICMP packet to travel from the source to a specific hop and back. This information allows us to assess network latency and identify potential bottlenecks. Higher RTT values may indicate network congestion or longer paths.

- Diagnostic Information: The traceroute command sometimes provides other diagnostic information, such as the IP addresses and hostnames of HOPS (Intermediate routers). This data can be useful in identifying specific network devices involved in the routing process. Traceroute also shows the number of packets sent to each hop, packet loss percentage, and the maximum time allowed for a reply.

![Screenshot (166)](https://github.com/NANDITHA90/-IP-LAB2/assets/85455463/8820287c-7f38-4aa6-87c5-b76e870705cf)
(Attaching [a]Try tracert over google.com  [b]Type tracert -d google.com)

**a)** It starts the traceroute to "google.com" and display the hops and round-trip times.
Number of hops the machine away from google.com : over a maximum of 30 hops.

(Performing the Operation again after some time for checking the results)
![Screenshot (167)](https://github.com/NANDITHA90/-IP-LAB2/assets/85455463/dfcc9059-ed97-473c-ad11-bc37cc71495e)

**b)** While performing the command again after some time, the results vary each time when we run it.
Network conditions are dynamic.
The routing path may change based on network congestion, traffic, and other factors.
The number of hops and round-trip times may differ in subsequent runs due to changes in the network topology, load balancing, or routing policies.

# 3) NETSTAT

**a)** Use netstat to display information about the routing table.

![image](https://github.com/NANDITHA90/-IP-LAB2/assets/85455463/37e6b680-d4b4-4da1-8b08-e0582d83291d)
![image](https://github.com/NANDITHA90/-IP-LAB2/assets/85455463/1d589ab7-cc1b-48e3-ab00-dcee361c77bc)

**b)** Use netstat to display about ethernet statistics.

- Using netstat -e

![image](https://github.com/NANDITHA90/-IP-LAB2/assets/85455463/5007f9e2-54e7-429a-b4da-86112ef5c51e)

- Using netstat -s

![Screenshot (172)](https://github.com/NANDITHA90/-IP-LAB2/assets/85455463/ddb052a6-0b4c-453a-8d68-e64029d01fc9)
![Screenshot (173)](https://github.com/NANDITHA90/-IP-LAB2/assets/85455463/ce844f79-787f-4724-abe7-4ea0f587e3f3)
![Screenshot (174)](https://github.com/NANDITHA90/-IP-LAB2/assets/85455463/fca1af72-5139-4d29-b528-86f1311dc78f)

# 4) NSLOOKUP

- The 'nslookup' (Name Server Lookup) command is a network tool.

- It is used to query Domain Name System (DNS) servers to obtain information about domain names or IP addresses.

- Its main purpose is to help users and system administrators troubleshoot DNS-related issues, gather DNS information, and perform DNS-related tasks.

- DNS Resolution: The most common use of nslookup is to resolve domain names to their corresponding IP addresses and vice versa.

- Checking DNS Records: nslookup allows us to query DNS records of different types, such as A records (IPv4 address), AAAA records (IPv6 address), MX records (mail exchange servers), CNAME records (canonical name), and more. This is useful for verifying the DNS configuration and troubleshooting issues related to specific DNS records.

- Testing DNS Servers: nslookup enables us to test the responsiveness and reliability of DNS servers by querying them directly.

- Troubleshooting Network Issues: When we are facing network connectivity issues, nslookup can help us identify if the problem is related to DNS resolution. If the name resolution fails or returns unexpected results, it can indicate DNS misconfigurations or issues with the DNS infrastructure.

- Analyzing DNS Propagation: When making changes to DNS records, such as updating the IP address of a website, nslookup can be used to check DNS propagation. This is helpful to see if the DNS changes have propagated across different DNS servers worldwide.

- Reverse DNS Lookup: nslookup can perform reverse DNS lookups, where we input an IP address, and it provides the corresponding domain name if available. This is useful for verifying the ownership of IP addresses.

**a)** Use nslookup to find out the internet address of the domain amrita.edu

![image](https://github.com/NANDITHA90/-IP-LAB2/assets/85455463/c2ef82ee-f668-4e61-9e99-b3c397516842)

**b)**  Mail exchanger for the domain google.com.

The mail exchanger (MX) records for the domain "google.com" indicate the mail servers responsible for handling incoming email messages for the domain. These MX records are used by other mail servers to determine where to deliver emails addressed to users at the "google.com" domain.

![image](https://github.com/NANDITHA90/-IP-LAB2/assets/85455463/0e53d6cd-049b-4dfb-9fe1-5afedee5916a)

**c)** Name server for amrita.edu.

![image](https://github.com/NANDITHA90/-IP-LAB2/assets/85455463/47a31805-7070-4e1e-8730-bec9a249ef34)

# 5) ARP and RARP
ARP (Address Resolution Protocol) and RARP (Reverse Address Resolution Protocol) are network protocols used in the TCP/IP protocol suite to map between IP addresses and MAC (Media Access Control) addresses in a local network.

**- ARP**
- used to resolve or map an IP address to the corresponding MAC address on a local area network (LAN).
- When a device wants to communicate with another device on the same LAN, it needs the MAC address of the target device to deliver the data at the link layer (data link layer) of the OSI model. ARP is used for this purpose.

**- RARP**
- older and less commonly used protocol than ARP.
-  Its purpose is the reverse of ARP: RARP is used to resolve a MAC address to the corresponding IP address on a local network.

**a)** Using arp command to find the gateway address and host systems hardware address.

![image](https://github.com/NANDITHA90/-IP-LAB2/assets/85455463/624fd495-0c14-4baf-9217-55874a06b144)

**b)** Finding the arp entries for a particular interface.

![image](https://github.com/NANDITHA90/-IP-LAB2/assets/85455463/cbb3b1e2-f5a8-4654-a3ff-be0a66a5ddd0)

**c)** Deleting an arp entry.

![image](https://github.com/NANDITHA90/-IP-LAB2/assets/85455463/16394495-7a32-4123-b2d4-7525cbd37c34)

**d)** Add and arp entry in arp cache.

![image](https://github.com/NANDITHA90/-IP-LAB2/assets/85455463/cb85dcbc-f1e4-43b6-b9b3-1f4460710be8)

# 6) TCPDUMP

**a)** Using tcpdump, getting the information about the general incoming network traffic with domain 
names.

![image](https://github.com/NANDITHA90/-IP-LAB2/assets/85455463/3a0300bc-eada-40f8-89e7-7b324aac617f)

**b)** Using tcpdump, get the information about the general incoming network traffic with ip
address on specific interface

![image](https://github.com/NANDITHA90/-IP-LAB2/assets/85455463/dbc944d1-f30d-4ac4-a697-958745e68e28)
![image](https://github.com/NANDITHA90/-IP-LAB2/assets/85455463/fd9aa6dd-8c50-44b8-8627-c483f6b4c333)

# 7) WIRESHARK

Using Evidence.pcapng as evidence file.

![image](https://github.com/NANDITHA90/-IP-LAB2/assets/85455463/a68312ba-f9d1-4bbe-9d61-5b27da4f86b9)

### A) Analyzing the traffic file.
- **Capture Traffic**: Using tool like Wireshark allows us to inspect the packets and understand the communication.
- **Filtering Relevant Packets**: Applying filters in Wireshark to isolate the packets that are relevant to the PING activity and the unknown IP address. Here we are using PING, so using ICMP for the filtering process.

Filtering by **ICMP**

![image](https://github.com/NANDITHA90/-IP-LAB2/assets/85455463/cdbb4a03-5036-422b-9d61-c32d0f9b338a)

After Filtering, we find **2 packets**.

![image](https://github.com/NANDITHA90/-IP-LAB2/assets/85455463/d7b46007-5e05-4147-8c56-a1e215b004b6)

**a)** Data Transferred: **70:61:73:73:21:40:23:24**
![image](https://github.com/NANDITHA90/-IP-LAB2/assets/85455463/564d78ad-f596-493e-bfd7-66bd6c05ca32)

**b)** Finding the source and destination IP of that log:
- Source : **192.168.31.89**
- Destination : **192.168.31.16**

**c)**   Data length (Bytes) and the checksum status on destination.
- Data length (Bytes) : **8**
- Checksum status on destination : **Good**

![image](https://github.com/NANDITHA90/-IP-LAB2/assets/85455463/244d6ae2-acb2-4468-85e4-e43081122f0a)

### B) Unencrypted Web Traffic.

![image](https://github.com/NANDITHA90/-IP-LAB2/assets/85455463/5e0f17e9-10db-4995-a0ed-d64c768d0176)

**a)** The name and type of file :
- Name : **http://192.168.31.67/.1.jpg**
- Type : **image/jpeg\r\n**

![image](https://github.com/NANDITHA90/-IP-LAB2/assets/85455463/f423bb1e-93ac-435b-89bc-221640b6e6ed)
![Screenshot (206)](https://github.com/NANDITHA90/-IP-LAB2/assets/85455463/254cff68-58c1-4364-b32b-61bfb555dd78)


**b)** Exporting the file from that web traffic, then analyzing the file for any secret information.

![Screenshot (188)](https://github.com/NANDITHA90/-IP-LAB2/assets/85455463/416f69a7-b629-4d77-a64a-e197f231c6f4)

**c)** The hostname in which the file is stored.

- Hostname : **192.168.31.67**

![Screenshot (188)](https://github.com/NANDITHA90/-IP-LAB2/assets/85455463/22a4797c-c8d2-42fc-96b4-066cf17ee887)

### C) Sensitive Information Via Call, the traffic has been captured.

**a)** Analyzing the traffic and finding those conversations and extracting the sensitive information in it.

![Screenshot (190)](https://github.com/NANDITHA90/-IP-LAB2/assets/85455463/4cccae4f-790d-4b98-95a4-dc7d9bf553a7)

**Conversation:**

- Hi.
- Hi customer support team.
- This is Sashi here.
- I would want to be as knapshot to clear this level.
- Could you help me with that?
- Okay, don't share this password to anyone.
- Sure,
- L for lassoer
- I for igive
- M for a Masterbilt
- B as a battlefield
- O as an outthrust
- Thank you.
- Alright thank you.

**b)** The call-ID when the status of the call is Ringing.

![Screenshot (193)](https://github.com/NANDITHA90/-IP-LAB2/assets/85455463/5e760eff-c8d9-4ef9-9bb5-2c332fe7b5d4)

![Screenshot (195)](https://github.com/NANDITHA90/-IP-LAB2/assets/85455463/8a999e09-3b6b-416c-9e1c-d28992eca1d1)

### D) Bluetooth Devices Communications

![Screenshot (197)](https://github.com/NANDITHA90/-IP-LAB2/assets/85455463/a7b51c3c-a6be-4192-85ab-d053eb970d4a)

**a)** WPA Handshake

![image](https://github.com/NANDITHA90/-IP-LAB2/assets/85455463/a51e6067-ce76-4eaf-b95f-55f94f0861a2)

ANonce: The random number generated by the access point and sent to the client. :
- **WPA Key Nonce: 2cd0a4368c93b6803ffe7f1ad80e286fee9813bba98fca5e14eebcb3be3a288c**

SNonce: Random number generated by the client and sent to the access point. :
- **WPA Key Nonce: 2cd0a4368c93b6803ffe7f1ad80e286fee9813bba98fca5e14eebcb3be3a288c**

MIC (Message Integrity Code): Value used to verify the integrity of the handshake messages.
- **WPA Key MIC: 00000000000000000000000000000000**

RSN (Robust Security Network) Information: Includes details about the encryption and authentication algorithms used.
- **WPA Key RSC: 0000000000000000**

PWK (Pair Wise Key):
- **.... .... .... 1... = Key Type: Pairwise Key**

![image](https://github.com/NANDITHA90/-IP-LAB2/assets/85455463/f1913850-083c-467c-a224-53ce4fd25a1f)

**b)** Geo-locating all the endpoint of wireless devices.

![image](https://github.com/NANDITHA90/-IP-LAB2/assets/85455463/de7cfdd9-2e87-45ec-8995-b553b26fa66a)
![image](https://github.com/NANDITHA90/-IP-LAB2/assets/85455463/a8dac9e5-6383-45f0-92d5-87fb28a3d5aa)

**c)** Protocol Level Information Transfer

![image](https://github.com/NANDITHA90/-IP-LAB2/assets/85455463/efda5afa-6019-4555-ac9c-330d9b054fb2)

