# nist-csf-dos-anlysis


Scenario
item-0-img-3.png
Review the scenario below. Then complete the step-by-step instructions.

You are a cybersecurity analyst working for a multimedia company that offers web design services, graphic design, and social media marketing solutions to small businesses. Your organization recently experienced a DoS attack, which compromised the internal network for two hours until it was resolved.

During the attack, your organization’s network services suddenly stopped responding due to an incoming flood of ICMP packets. Normal internal network traffic could not access any network resources. The incident management team responded by blocking incoming ICMP packets, stopping all non-critical network services offline, and restoring critical network services.

The company’s cybersecurity team then investigated the security event. They found that a malicious actor had sent a flood of ICMP pings into the company’s network through an unconfigured firewall. This vulnerability allowed the malicious attacker to overwhelm the company’s network through a distributed denial of service (DoS) attack.

To address this security event, the network security team implemented:

A new firewall rule to limit the rate of incoming ICMP packets
Source IP address verification on the firewall to check for spoofed IP addresses on incoming ICMP packets
Network monitoring software to detect abnormal traffic patterns
An IDS/IPS system to filter out some ICMP traffic based on suspicious characteristics





Incident report analysis
Instructions
As you continue through this course, you may use this template to record your findings after completing an activity or to take notes on what you've learned about a specific tool or concept. You can also use this chart as a way to practice applying the NIST framework to different situations you encounter.
Summary
A multimedia design & marketing company experienced a two-hour Denial of Service (DoS) attack that rendered internal network services unresponsive. The incident was caused by an unconfigured perimeter firewall that allowed an external attacker to flood the network with high-volume ICMP (ping) traffic. The incident management team contained the attack by blocking incoming ICMP packets, temporarily taking noncritical network services offline, and restoring core network operations once traffic normalized.
Identify
-Attack Type: Denial of Service (DoS) / ICMP Ping Flood.

-Vulnerability: Unconfigured firewall lacking ICMP packet filtering and rate-limiting controls.

-Affected Systems: Internal network infrastructure, router processing capacity, firewall performance, and local network resources.

-Impact: Two hours of complete internal network unavailability, halting employee productivity. No data exfiltration or system destruction occurred.
Protect
-Firewall Configuration: Enforce strict rate-limiting rules on incoming ICMP traffic and block unapproved external ICMP requests.

-Source IP Verification: Implement ingress filtering and Unicast Reverse Path Forwarding (uRPF) to detect and drop spoofed source IP addresses.

-Network Segmentation: Isolate critical internal assets, production databases, and administrative subnets from public-facing boundaries using VLANs and Access Control Lists (ACLs).


Detect
-Traffic Monitoring: Deploy network monitoring tools (e.g., NetFlow/sFlow analyzers) to establish baseline traffic patterns and alert on sudden volume spikes.
-IDS/IPS Deployment: Configure Intrusion Detection/Prevention Systems with signature- and anomaly-based rules to identify and automatically drop suspicious ICMP flood characteristics.
-Log Aggregation: Route firewall, router, and network logs to a centralized Security Information and Event Management (SIEM) system for real-time threat analysis.


Respond
-Containment & Mitigation: Execute pre-defined firewall drop rules to isolate malicious ICMP traffic without shutting down essential internal subnets.

-Upstream Coordination: Engage the Internet Service Provider (ISP) for upstream traffic scrubbing or blackhole routing if volumetric attacks exceed perimeter bandwidth.

-Post-Incident Analysis: Review packet captures (.pcap), firewall logs, and IDS alerts to conduct a root-cause investigation and document lessons learned.


Recover
-Phased Restoration: Bring critical infrastructure online first (DNS, core routing, primary authentication), followed by non-critical graphic design and marketing web portals.

-System Verification: Perform integrity and performance checks to confirm normal network latency and ensure systems are operating securely.

-Communication: Update internal personnel and management on system status and post-incident security enhancements.






Reflections/Notes: A perimeter firewall without explicit baseline filtering rules is an opening vector for simple volumetric attacks. Even basic ICMP traffic can take down an entire operational network if left unprotected. Applying a NIST CSF Identify, Protect, Detect, Respond, Recover) ensures that a security team looks beyond immediate containment to establish long-term prevention, rapid, detection, and structured recovery plans.


