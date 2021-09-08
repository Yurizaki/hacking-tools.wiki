# Scanning Notes
## TCP
80/tcp    open  http        Apache httpd 1.3.20 ((Unix)  (Red-Hat/Linux) mod_ssl/2.8.4 OpenSSL/0.9.6b)
Information disclosure - 404 page found
OSVDB-877: HTTP TRACE method is active, suggesting the host is vulnerable to XST (cross site scripting)
mod_ssl/2.8.4 - mod_ssl 2.8.7 and lower are vulnerable to a remote buffer overflow which may allow a remote shell. http://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2002-0082, OSVDB-756.
Webalizer Version 2.01 - http://192.168.81.129/usage/usage_202006.html

## SMB
Samba (2.2.1a)
22/tcp    open  ssh         OpenSSH 2.9p2 (protocol 1.99)

## SSH
80/443 - 192.168.81.129 - 20:54 06/08/21 - Dedfault web page running Apache on Redhad linux.nI
OpenSSH 2.9p2

# Order of attack
Port 80 (TCP)
* 80/443 potentially vulnerable to https://www.exploit-db.com/exploits/764 [OpenLuck]

Port 139 (SMB)
* vulnerable to https://www.rapid7.com/db/modules/exploit/linux/samba/trans2open/
* https://www.exploit-db.com/exploits/7
* https://www.exploit-db.com/exploits/10

Port 443 (SSH)