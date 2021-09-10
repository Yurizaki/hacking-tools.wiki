Perform an smb exploit 

# Identify the exploit+
First identify what exploit we want to execute
* searchsploit <exploit>
  * searchsploit samba 2.2
    * in the result: trans2open

![image](https://user-images.githubusercontent.com/8808090/132908108-ac3f1b45-c59e-488a-b332-214343f99d21.png)


# Find tool in Metasploit
Open metaploit
* msfconsole

From our research we found out that the target is running a version of Redhat Linux, therefore we know to use the second trans2open module in this list from metasploit

![image](https://user-images.githubusercontent.com/8808090/132908259-8be945be-bd9f-4f53-8edb-a7dcdb6b9008.png)

# Configure the tool
* Notice the payload defaults to the staged payload (linux/x86/meterpreter/reverse_tcp).
* Notice the RHOSTS is not set (the target to exploit)
* Notice LHOST (our machine) and LPORT (the port being opened) Ensure the LHOST is the IP of your machine.
* Under target notice what exploits are available to run

![image](https://user-images.githubusercontent.com/8808090/132909243-8326f92f-c49d-43bb-b133-327bc6c6affb.png)

Set the target host and confirm the RHOSTS is set appropriatly, confirm what exploits are available.

![image](https://user-images.githubusercontent.com/8808090/132909518-7afa51a3-862c-4de0-9ca8-d016268d1a7e.png)

# Run the exploit
Using the run or exploit command execute the exploit

Notice however that the exploit fails, it attempts to connect and opens various sessions, but all seem to get "Reason Died" and the exploit fails.
* Remember before the payload we are using (linux/x86/meterpreter/reverse_tcp)

![image](https://user-images.githubusercontent.com/8808090/132909636-385c9df8-3331-41ed-945e-f7c6832fb73d.png)

# Modify the payload
Modify the payload using set payload, using tab autocomplete you can see all the different types of payloads available for this type of exploit.

![image](https://user-images.githubusercontent.com/8808090/132909994-e5ed5f56-1fef-4b74-9251-7b81471f7dbd.png)

# Successfully Exploit
Now rerunning the exploit should allow us to connect to the target machine, and typing out commands shows us that we are no root user on the targets machine.

![image](https://user-images.githubusercontent.com/8808090/132910106-514f6554-2afc-4d00-9cf7-c333545beec5.png)

# FYI
Port 4444 is a default meterpreter port - Antivirus will most likely identify that immediatly