**Hash Types & Identification**

* A hash is a fixed-length string generated from input data.

* Used for security, integrity, and authentication.

**Key Properties**

* Deterministic

* Fixed length

* Fast computation

**Common Hash Types**

* MD5 (128-bit)

* SHA-1 (160-bit)

* SHA-256 (256-bit)

* SHA-512 (512-bit)

**Hash Identification**

* 32 chars → MD5

* 40 chars → SHA1

* 64 chars → SHA256

* 128 chars → SHA512

**Hashing**

Hashing is a process of converting input data into a fixed-length string using a

mathematical algorithm.

**Tools for Hash Identification**

* hashid (Kali Linux)
 
* Hash Identifier CyberChef

**Where Hashing is Used**

* Password storage
  
* File integrity 

* checking Digital signatures

* SSL/TLS encryption

**Hashing vs Encryption**

Hashing is irreversible.
 
Encryption can be reversed using a key.

**Tools for Cracking**

John the Ripper Hashcat

**RAR Password Cracking using John**

1. rar2john file.rar > hash.txt
 
2. john hash.txt 

3. john --show hash.txt
 
4. john --wordlist=rockyou.txt hash.txt



