# 1) PING
 
a) Using ping on google.com and documenting the results based on the output received. [Finding the IP
address, Time to live value, and round-trip time value].

![image](https://github.com/NANDITHA90/-IP-LAB2/assets/85455463/be9477af-59f6-49d9-9e52-9d458188578e)

b) By default, ping will send 4 packets to check the details, here you must send 8 packets to
check the output over google.com.

Purpose of having many packets is advantageous. 

- Statistical Reliability: By sending multiple packets, we can calculate more reliable statistics, such as average round-trip time, packet loss rate, and standard deviation. With just a few packets, the results may have more possibility to get harmed (kind of risk) to fluctuations caused by temporary network issues.

- Packet Loss Detection: Sending more packets allows us to identify potential packet loss issues. If some packets are lost during the process, it can indicate network congestion or connectivity problems.

- Response Time Variability: The RTT (Round-Trip Time) values can vary from packet to packet due to network conditions. Collecting multiple RTT values helps us to understand the variability of response times.

- Path Diversity: In some situations, network traffic might be routed differently for different packets. By sending more packets, we can know if the paths taken by different packets show any significant differences.

- Network Fluctuations: Network conditions can change over time. By sending more packets, we can observe how the network performance evolves during the process of Ping command test.

c) Ping-ing your local host.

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

a) It starts the traceroute to "google.com" and display the hops and round-trip times.
Number of hops the machine away from google.com : over a maximum of 30 hops.

(Performing the Operation again after some time for checking the results)
![Screenshot (167)](https://github.com/NANDITHA90/-IP-LAB2/assets/85455463/dfcc9059-ed97-473c-ad11-bc37cc71495e)

b) While performing the command again after some time, the results vary each time when we run it.
Network conditions are dynamic.
The routing path may change based on network congestion, traffic, and other factors.
The number of hops and round-trip times may differ in subsequent runs due to changes in the network topology, load balancing, or routing policies.

# 3) NETSTAT

a) Use netstat to display information about the routing table.

![image](https://github.com/NANDITHA90/-IP-LAB2/assets/85455463/37e6b680-d4b4-4da1-8b08-e0582d83291d)
![image](https://github.com/NANDITHA90/-IP-LAB2/assets/85455463/1d589ab7-cc1b-48e3-ab00-dcee361c77bc)

b) Use netstat to display about ethernet statistics.

- Using netstat -e

![image](https://github.com/NANDITHA90/-IP-LAB2/assets/85455463/5007f9e2-54e7-429a-b4da-86112ef5c51e)

- Using netstat -s

![Screenshot (172)](https://github.com/NANDITHA90/-IP-LAB2/assets/85455463/ddb052a6-0b4c-453a-8d68-e64029d01fc9)
![Screenshot (173)](https://github.com/NANDITHA90/-IP-LAB2/assets/85455463/ce844f79-787f-4724-abe7-4ea0f587e3f3)
![Screenshot (174)](https://github.com/NANDITHA90/-IP-LAB2/assets/85455463/fca1af72-5139-4d29-b528-86f1311dc78f)





