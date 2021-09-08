#### NMAP

##### Scan Example
Example nmap scan. Some information has been exluded. Gives us a list of ports open and running software, what that software is, and general information on the target device.
* Notice a port open running SMB
* Good ports to begin scanning/enumerating/attacking
  * Port 80 - TCP
  * Port 139 - SMB
  * Port 443 - HTTPS

nmap -T4 -p- -A
	-T4 nmap has a choice of spead -T 1 -> 5
	-p- scan for all ports, if not passed - will scan the most popular ports only, approx 65000 ports, need to know all which are open
	-p- means scan all ports
	-p X,X scan specific ports
	-A everything, tell me everything that you can find
	
nmap - network map
	scans for open ports
	stealth scanning -sS
		even tho its stealth it can still be detected.
		SYN - open port responds SYNACK
		nmap sends RST (lmao jk not really) - resets the connection so con isn't made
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
##### Checking out the target
On our machine we go to the targets IP address: 192.168.81.129
Upon doing so we are greeted with the following default web server page. This is an automatic flag, a finding, its not exploitable but tells us about the architecture and clients hygeine.
If we can access a web host like this, we can possibly find the website in another directory. Or they could not be be hosting a website but have the ports open, if so, that is poor hygiene, that could mean there are further potential vulnerabilities
![image](https://user-images.githubusercontent.com/8808090/132257446-004445c7-1a88-445a-9d7a-cf4d845793e4.png)
![image](https://user-images.githubusercontent.com/8808090/132257463-35dc46ee-4ecc-4b5e-b6e1-ea6c6f74432c.png)

##### Vulnerability Scanning
An example Nikto scan. Good for basic scanning, but can be easily blocked. Does Directory busting for us.
Detecting the server technology and version, OS, port info. Can notify technology thats outdated and what the technology could be vulnerable to.... especially remote vulnerabilities... which can be findings
* Notice
  * mod_ssl/2.8.4 - mod_ssl 2.8.7 and lower are vulnerable to a remote buffer overflow which may allow a remote shell. http://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2002-0082, OSVDB-756.
  * OSVDB-877: HTTP TRACE method is active, suggesting the host is vulnerable to XST (cross site scripting)
```
└─$ sudo nikto -h http://192.168.81.129/ 
- Nikto v2.1.6
---------------------------------------------------------------------------
+ Target IP:          192.168.81.129
+ Target Hostname:    192.168.81.129
+ Target Port:        80
+ Start Time:         2021-09-06 16:01:50 (GMT-4)
---------------------------------------------------------------------------
+ Server: Apache/1.3.20 (Unix)  (Red-Hat/Linux) mod_ssl/2.8.4 OpenSSL/0.9.6b
+ Server may leak inodes via ETags, header found with file /, inode: 34821, size: 2890, mtime: Wed Sep  5 23:12:46 2001
+ The anti-clickjacking X-Frame-Options header is not present.
+ The X-XSS-Protection header is not defined. This header can hint to the user agent to protect against some forms of XSS
+ The X-Content-Type-Options header is not set. This could allow the user agent to render the content of the site in a different fashion to the MIME type
+ mod_ssl/2.8.4 appears to be outdated (current is at least 2.8.31) (may depend on server version)
+ Apache/1.3.20 appears to be outdated (current is at least Apache/2.4.37). Apache 2.2.34 is the EOL for the 2.x branch.
+ OpenSSL/0.9.6b appears to be outdated (current is at least 1.1.1). OpenSSL 1.0.0o and 0.9.8zc are also current.
+ OSVDB-27487: Apache is vulnerable to XSS via the Expect header
+ Allowed HTTP Methods: GET, HEAD, OPTIONS, TRACE 
+ OSVDB-877: HTTP TRACE method is active, suggesting the host is vulnerable to XST
+ OSVDB-838: Apache/1.3.20 - Apache 1.x up 1.2.34 are vulnerable to a remote DoS and possible code execution. CAN-2002-0392.
+ OSVDB-4552: Apache/1.3.20 - Apache 1.3 below 1.3.27 are vulnerable to a local buffer overflow which allows attackers to kill any process on the system. CAN-2002-0839.
+ OSVDB-2733: Apache/1.3.20 - Apache 1.3 below 1.3.29 are vulnerable to overflows in mod_rewrite and mod_cgi. CAN-2003-0542.
+ mod_ssl/2.8.4 - mod_ssl 2.8.7 and lower are vulnerable to a remote buffer overflow which may allow a remote shell. http://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2002-0082, OSVDB-756.
+ ///etc/hosts: The server install allows reading of any system file by adding an extra '/' to the URL.
+ OSVDB-682: /usage/: Webalizer may be installed. Versions lower than 2.01-09 vulnerable to Cross Site Scripting (XSS).
+ OSVDB-3268: /manual/: Directory indexing found.
+ OSVDB-3092: /manual/: Web server manual found.
+ OSVDB-3268: /icons/: Directory indexing found.
+ OSVDB-3233: /icons/README: Apache default file found.
+ OSVDB-3092: /test.php: This might be interesting...
+ /wp-content/themes/twentyeleven/images/headers/server.php?filesrc=/etc/hosts: A PHP backdoor file manager was found.
+ /wordpresswp-content/themes/twentyeleven/images/headers/server.php?filesrc=/etc/hosts: A PHP backdoor file manager was found.
+ /wp-includes/Requests/Utility/content-post.php?filesrc=/etc/hosts: A PHP backdoor file manager was found.
+ /wordpresswp-includes/Requests/Utility/content-post.php?filesrc=/etc/hosts: A PHP backdoor file manager was found.
+ /wp-includes/js/tinymce/themes/modern/Meuhy.php?filesrc=/etc/hosts: A PHP backdoor file manager was found.
+ /wordpresswp-includes/js/tinymce/themes/modern/Meuhy.php?filesrc=/etc/hosts: A PHP backdoor file manager was found.
+ /assets/mobirise/css/meta.php?filesrc=: A PHP backdoor file manager was found.
+ /login.cgi?cli=aa%20aa%27cat%20/etc/hosts: Some D-Link router remote command execution.
+ /shell?cat+/etc/hosts: A backdoor was identified.
+ 8724 requests: 0 error(s) and 30 item(s) reported on remote host
+ End Time:           2021-09-06 16:02:15 (GMT-4) (25 seconds)
```
##### Directory busting
Web servers can have hundreds or thousands of well known web pages and directories of common file extensions. We can use a directory busting tool which will scan a servers url against a common set of names to find what paths, files, folders, extensions exist on the server.
![image](https://user-images.githubusercontent.com/8808090/132260264-d466c34d-4830-44eb-96f3-87cfd3e90f75.png)

##### Information disclosure problems
As can be seen by this image as well as several others from the scans, servers headers disclose version information.
![image](https://user-images.githubusercontent.com/8808090/132260785-45702853-2db4-446f-b6b1-75594c30716c.png)

### Burpe suit
Send to repeater
ALlows you to modify the request in real time and see the response of that modified request