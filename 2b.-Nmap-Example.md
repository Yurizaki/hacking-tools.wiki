nmap - network map, scans for open ports

Stealth scanning can be added with -sS, even tho its stealth it can still be detected.
SYN - open port responds SYNACK nmap sends RST (lmao jk not really) - resets the connection so con isn't made

To Run the cmd:
`nmap -T4 -p- -A`
* -T4 nmap has a choice of spead -T 1 -> 5
* -p- scan for all ports, if not passed - will scan the most popular ports only, approx 65000 ports, need to know all which are open
* -p- means scan all ports
* -p X,X scan specific ports
* -A everything, tell me everything that you can find

# Scan Example
Example nmap scan. Some information has been exluded. Gives us a list of ports open and running software, what that software is, and general information on the target device.

* Notice a port open running SMB
* Good ports to begin scanning/enumerating/attacking
  * Port 80 - TCP
  * Port 139 - SMB
  * Port 443 - HTTPS
```
└─$ sudo nmap -T4 -p- -A 192.168.81.129  
Starting Nmap 7.91 ( https://nmap.org ) at 2021-09-06 13:29 EDT
Nmap scan report for 192.168.81.129
Not shown: 65529 closed ports
PORT      STATE SERVICE     VERSION
22/tcp    open  ssh         OpenSSH 2.9p2 (protocol 1.99)
80/tcp    open  http        Apache httpd 1.3.20 ((Unix)  (Red-Hat/Linux) mod_ssl/2.8.4 OpenSSL/0.9.6b)
111/tcp   open  rpcbind     2 (RPC #100000)
139/tcp   open  netbios-ssn Samba smbd (workgroup: MYGROUP)
443/tcp   open  ssl/https   Apache/1.3.20 (Unix)  (Red-Hat/Linux) mod_ssl/2.8.4 OpenSSL/0.9.6b
32768/tcp open  status      1 (RPC #100024)

MAC Address: 00:0C:29:1F:83:C2 (VMware)
Device type: general purpose
Running: Linux 2.4.X
OS CPE: cpe:/o:linux:linux_kernel:2.4
OS details: Linux 2.4.9 - 2.4.18 (likely embedded)
Network Distance: 1 hop

Host script results:
|_clock-skew: 2h37m42s
|_nbstat: NetBIOS name: KIOPTRIX, NetBIOS user: <unknown>, NetBIOS MAC: <unknown> (unknown)
|_smb2-time: Protocol negotiation failed (SMB2)

TRACEROUTE
HOP RTT     ADDRESS
1   1.35 ms 192.168.81.129

OS and Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 66.76 seconds
```