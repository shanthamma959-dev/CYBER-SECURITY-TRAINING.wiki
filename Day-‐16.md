**IP Addressing & Binary Conversion**

Complete guide to IP addressing, binary conversion, subnet mask, network & host parts.

What is an IP Address?

IPv4 = 32-bit address

Written in 4 octets

Example: 192.168.1.1

**Binary**

Binary uses 0 and 1

Computers understand binary

Each octet = 8 bits

Binary Place Values are as follows

128 64 32 16 8 4 2 1

Used to convert decimal to binary

Decimal to Binary Conversion

Example:

192 = 128 + 64 = 11000000

168 = 10101000

1 = 00000001

Full IP Conversion Example

192.168.1.1=11000000.10101000.00000001.00000001


**What is Subnet Mask?**

Used to divide network and host

Example: 255.255.255.0

Subnet Mask in Binary are as follows

255.255.255.0=11111111.11111111.11111111.00000000

1s = Network Part

0s = Host Part

First 24 bits = Network

Last 8 bits = Host

**How to Identify Network & Host**

Check subnet mask

Count number of 1s

Remaining bits = host

**Uses of Network Part**

* Used in routing

* Identify network

* Subnetting

**Uses of Host Part**

* Identify devices

* Assign unique IP

* Communication inside network









