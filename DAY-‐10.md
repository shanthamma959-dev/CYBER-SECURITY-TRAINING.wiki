**Kali Linux User & Group Management -**
**Professional Notes**

**1. Introduction**

User and group management in Kali Linux is essential for controlling access, maintaining security,
and managing system resources efficiently.

**2. Creating a New User**

Command: sudo adduser username

Example: sudo adduser arul

This creates a new user, home directory (/home/arul), and prompts for password and details.

**3. Setting Password**

Command: sudo passwd username

Example: sudo passwd arul

Used to set or update the user password.

**4. Granting Sudo Access**

Command: sudo usermod -aG sudo username

Example: sudo usermod -aG sudo arul

Allows the user to execute administrative commands.

**5. Verifying User**

Command: id username

Example: id arul

Displays UID, GID, and group memberships.

**6. Switching User**

Command: su - username

Example: su - arul

Switch to the newly created user.

**7. Viewing All Users**

Command: cat /etc/passwd

Lists all users in the system.

**8. Creating a Group**

Command: sudo groupadd groupname

Example: sudo groupadd developers

Creates a new group.

**9. Verifying Group**

Command: cat /etc/group

Example Output: developers:x:1002:

Confirms group creation.

**10. Adding User to Group**

Command: sudo usermod -aG groupname username

Example: sudo usermod -aG developers arul

Adds user 'arul' to 'developers' group.

**11. Checking Group Membership**

Command: groups username

Example: groups arul

Output: arul developers

**12. Importance in Cybersecurity**

Proper user and group management ensures controlled access, prevents unauthorized usage, and
supports the principle of least privilege.

**Conclusion**

Effective user and group management is critical for secure and efficient Linux system
administration.