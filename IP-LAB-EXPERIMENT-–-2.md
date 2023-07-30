# 1) PING 
Using ping on google.com and documenting the results based on the output received. [Finding the IP
address, Time to live value, and round-trip time value].


# 2) TRACERT
- Hop-by-Hop Route Visualization: Tracert visualizes the route taken by packets as they traverse the network from the source to the destination. The command displays a list of HOPS (Intermediate Routers) along the way and provides valuable information about round-trip times to each hop. This helps in diagnosing connectivity issues and understanding the network path.

- Round-Trip Time (RTT) Statistics: Tracert display the round-trip time (RTT) for each hop. RTT represents the time taken for an ICMP packet to travel from the source to a specific hop and back. This information allows us to assess network latency and identify potential bottlenecks. Higher RTT values may indicate network congestion or longer paths.

- Diagnostic Information: The traceroute command sometimes provides other diagnostic information, such as the IP addresses and hostnames of HOPS (Intermediate routers). This data can be useful in identifying specific network devices involved in the routing process. Traceroute also shows the number of packets sent to each hop, packet loss percentage, and the maximum time allowed for a reply.

![Screenshot (166)](https://github.com/NANDITHA90/-IP-LAB2/assets/85455463/8820287c-7f38-4aa6-87c5-b76e870705cf)
(Attaching [a]Try tracert over google.com  [b]Type tracert -d google.com)

a) It starts the traceroute to "google.com" and display the hops and round-trip times.
Number of hops the machine away from google.com : over a maximum of 30 hops.

b) While performing the command again after some time, the results vary each time when we run it.
Network conditions are dynamic.
The routing path may change based on network congestion, traffic, and other factors.
The number of hops and round-trip times may differ in subsequent runs due to changes in the network topology, load balancing, or routing policies.

When comparing the output of tracert between different runs, focus on the overall trend and patterns rather than minute differences in hop counts or RTT values. If you notice significant variations or consistently poor connectivity to "google.com," it may be worth investigating further for potential network issues.






