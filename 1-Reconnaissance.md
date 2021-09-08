### Reconnaissance
Reconnaissance is the first stage of ethical hacking. It can be either active or passive.
* The __active approach__, closely ties into the second phase of ethical hacking, Scanning & Enumeration, using tools such as nmap, nessus, etc... scanning actively against ports, ips, running software & their version etc....
* The __passive approach__ is more to do with searching online, using lookup tools, searching for company names, pictures, socials, details, users, etc... Just not performing anything active against an individual or company. 

#### Passive Reconnaissance
Can be related to either gathering information on the targets physical location information or the targets social job information.
* __Location information__ can be anything related to, satellite imagery, drone recon, building & ground layout.
  * More detailed info on badge reader locations, secured doors, smoke & lunch break areas, security office & patrols, cctv, fencing, etc...
* __Job information__ can be anything related to the employees details which can be found online, such as their name, job title, appearance, phone number, email, addresses, hobbies, etc...
  * Focus on the photos which could aid in location information, such as desks, areas, laptops and other machines around, what is on their desktop, what tools do they use, any other people in the photo, etc... 

As well as the above, reconnaissance can be made on the targets web and hosts details. There are 4 specific areas to look for:
* Target Validation - ❗ Before performing any further steps, validate the target before attacking (even before reconnaissance)
* Finding Subdomains
* Finger printing - Whats running on a website/host, what services are running, what versions of the applications are running, what ports are open, what version of protocols are they using on the port etc...
  * Can be used in active reconnaissance, for passive reconnaissance, utilise whats already published on the web. 
* Data Breaches - Credentials dumped, breached incidents of the past that has leaked data

#### Web information gathering
One of the first tasks is to identify what subdomains are available. This is important as there could be many third layer subdomains i.e. X.tesla.com, or further layer subdomains, X.X.tesla.com, these subdomains could have unsecured access as they could have been set public by mistake by developers or testers. These could be forms, provide more information, provide further access to exploit.

#### Identifying Technologies
The following tools can be used to identify what technologies are being user for the running of a website/server. [Builtwith], Wapplyzer, WhatWeb
The purpose of this exercise is that identifying what technologies are in use, and identify what versions of those technologise are in user, can help us narrow down the possible attack vectors to take. i.e. Seeing a website running Drupel  in PHP, means that we can look up exploits for Drupel and PHP. 
