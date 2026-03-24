**Reconnaissance, Scanning &**
**Vulnerabilities**

**1. Reconnaissance (Information Gathering)**

Reconnaissance is the first phase of hacking where the attacker collects information about the
target system.

**Tools Used:**

1 **whois**: Used to get domain registration details such as owner, IP address, and hosting
provider.

2 **nslookup**: Used to find DNS records and map domain names to IP addresses.

3 **Maltego**: A tool used for gathering intelligence and visualizing relationships between entities.

**2. Scanning (Network Mapping)**

Scanning is used to identify active systems, open ports, services, and vulnerabilities in the target
network.

**Types of Scanning:**

**1 Port Scanning**: Identifies open ports and running services.

**2 Vulnerability Scanning**: Detects security weaknesses in systems.

**3 Network Scanning**: Discovers devices connected to the network.

**4 Web Vulnerability Scanning (Nikto)**: Scans web servers for vulnerabilities and
misconfigurations.

**Tools & Example Commands:**

**1 nmap**: Used for scanning networks and identifying open ports. Example: nmap -p-

**2 Nikto**: Web server scanner used to find vulnerabilities. Example: nikto -h http://example.com

**3. Vulnerabilities**

Vulnerabilities are weaknesses in a system that attackers can exploit.

**Common Vulnerabilities:**

**1 SQL Injection**: A technique where attackers inject malicious SQL queries to manipulate
databases.

**2 XSS (Cross-Site Scripting)**: Allows attackers to inject malicious scripts into web pages viewed
by users.