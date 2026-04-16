**NETWORKING NOTES: IP, SUBNETTING &**
**SUBNET MASK**

1. What is an IP Address?

An IP address is a unique identifier for a device in a network. Example: 192.168.1.1

IPv4 Structure:

- 32 bits total

- 4 bytes (each 8 bits)

- Example: 192.168.1.1

2. Bits and Bytes

- 1 Byte = 8 bits

- IPv4 = 32 bits = 4 bytes

Formula:

Bits = Bytes × 8

Bytes = Bits ÷ 8

3. Network and Host

IP is divided into:

- Network part (identifies network)

- Host part (identifies device)

Example:

192.168.1.10/24

Network: 192.168.1

Host: 10

4. What is Subnetting?

Subnetting is dividing a large network into smaller networks.

5. What is Subnet Mask?

It defines network and host parts.

- 1s = Network

- 0s = Host

Example:

/24 = 255.255.255.0

6. CIDR Notation

CIDR shows number of network bits.

Example: /26 = 26 network bits

7. Finding Subnet Mask Manually

Steps:

1. Write 32 bits

2. Fill CIDR bits with 1s

3. Remaining with 0s

4. Convert to decimal

Example:

/26 = 11111111.11111111.11111111.11000000 = 255.255.255.192

8. Hosts Calculation

Formula: 2^host_bits - 2

Example: /24 → 8 bits → 254 hosts

9. Block Size

Block size = 256 - subnet value

Example: 192 → block size = 64

10. Uses of Subnetting

- Efficient IP usage

- Improves security

- Network management

- Reduces traffic

11. Common Subnet Masks

/24 → 255.255.255.0

/25 → 255.255.255.128

/26 → 255.255.255.192

/27 → 255.255.255.224

Summary:

- IPv4 = 32 bits

- Subnet mask splits network & host

- Subnetting improves performance and security