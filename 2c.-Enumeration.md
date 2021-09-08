# Enumerating SMB
SMB is a file sharing tool. Scnerios where this would be used are:
* Common server that many users can access, a file share.
* Printer/scanning, when scanning a document the document may appear in a file share folder on your network.
The type of version of SMB can be used to exploit.

A snippet from running auxiliary(scanner/smb/smb_version from msfconsole. 
* Notice Samba 2.2.1a
```

msf6 auxiliary(scanner/smb/smb_version) > run
[*] 192.168.81.129:139    - SMB Detected (versions:) (preferred dialect:) (signatures:optional)
[*] 192.168.81.129:139    -   Host could not be identified: Unix (Samba 2.2.1a)
[*] 192.168.81.129:       - Scanned 1 of 1 hosts (100% complete)
[*] Auxiliary module execution completed
msf6 auxiliary(scanner/smb/smb_version) > 

```

Running a tool called smbclient
* Notice
  * Cannot get access just to the domain without authentication
  * There are 2 fileshares however, IPC$ and ADMIN$
```

└─$ smbclient -L \\\\192.168.81.129\\
Server does not support EXTENDED_SECURITY  but 'client use spnego = yes' and 'client ntlmv2 auth = yes' is set
Anonymous login successful
Enter WORKGROUP\kali's password: 

        Sharename       Type      Comment
        ---------       ----      -------
        IPC$            IPC       IPC Service (Samba Server)
        ADMIN$          IPC       IPC Service (Samba Server)
Reconnecting with SMB1 for workgroup listing.
Server does not support EXTENDED_SECURITY  but 'client use spnego = yes' and 'client ntlmv2 auth = yes' is set
Anonymous login successful

        Server               Comment
        ---------            -------
        KIOPTRIX             Samba Server

        Workgroup            Master
        ---------            -------
        MYGROUP              KIOPTRIX

```


Trying to connect to ADMIN$ with anonymous access fails:
```

└─$ smbclient \\\\192.168.81.129\\ADMIN$
Server does not support EXTENDED_SECURITY  but 'client use spnego = yes' and 'client ntlmv2 auth = yes' is set
Anonymous login successful
Enter WORKGROUP\kali's password: 
tree connect failed: NT_STATUS_WRONG_PASSWORD

```


Connecting to the IPC$ file share is a success, however when attempting to invoke any commands we hit a dead end
```

─$ smbclient \\\\192.168.81.129\\IPC$ 
Server does not support EXTENDED_SECURITY  but 'client use spnego = yes' and 'client ntlmv2 auth = yes' is set
Anonymous login successful
Enter WORKGROUP\kali's password: 
Try "help" to get a list of possible commands.
smb: \> ls - la
NT_STATUS_NETWORK_ACCESS_DENIED listing \-

```

# Enumerating SSH
Simply attempting to connect to ssh is enopugh, when even attemoting a password you are beginning to exploit

Making a connection
Notice
* There isn't much more to do here, what is important about this approach is to check if there are any company banners with any details present when making the connection.

```

┌──(kali㉿kali)-[~]
└─$ ssh 192.168.81.129                
Unable to negotiate with 192.168.81.129 port 22: no matching key exchange method found. Their offer: diffie-hellman-group-exchange-sha1,diffie-hellman-group1-sha1
┌──(kali㉿kali)-[~]
└─$ ssh 192.168.81.129 -oKexAlgorithms=+diffie-hellman-group1-sha1 
Unable to negotiate with 192.168.81.129 port 22: no matching cipher found. Their offer: aes128-cbc,3des-cbc,blowfish-cbc,cast128-cbc,arcfour,aes192-cbc,aes256-cbc,rijndael128-cbc,rijndael192-cbc,rijndael256-cbc,rijndael-cbc@lysator.liu.se
┌──(kali㉿kali)-[~]
└─$ ssh 192.168.81.129 -oKexAlgorithms=+diffie-hellman-group1-sha1 -c aes128-cbc  
The authenticity of host '192.168.81.129 (192.168.81.129)' can't be established.
RSA key fingerprint is SHA256:VDo/h/SG4A6H+WPH3LsQqw1jwjyseGYq9nLeRWPCY/A.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '192.168.81.129' (RSA) to the list of known hosts.
kali@192.168.81.129's password: 

```
