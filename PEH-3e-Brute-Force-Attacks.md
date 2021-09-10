SSH may sometimes be a low hanging fruit..

If we see SSH, we can try to brute force against it or use default creds.
* To test password stength
* Test against default passwords
* See how well the Blue team perform, do they see us brute forcing?

Pen test can be as loud as possible, not necassarily a Red team excercise.

# Hydra
is a specific brute force tool

* -l the user
* -P the password list
  * /usr/share/wordlists/ is a directory in Kali that contains lists of common words for specific scenarios
* -t the number of threads
* -V verbose printing
```hydra -l root -P /usr/share/wordlists/metasploit/unix_passwords.txt ssh://192.168.81.129 -t 4 -V```

![image](https://user-images.githubusercontent.com/8808090/132918233-97365d5c-98e3-4aaa-9541-fb6fb4e83a8a.png)

# Metasploit auxiliary(scanner/ssh/ssh_login)
auxiliary(scanner/ssh/ssh_login) is a tool within Metasploit

Ensure to set the
* RHOSTS the target to attack
* USERNAME the username of the target
* PASS_FILE the words list
* THREADS to speed things up

![image](https://user-images.githubusercontent.com/8808090/132918481-192208fa-19b0-4265-9078-f4e7bcd89212.png)

![image](https://user-images.githubusercontent.com/8808090/132918899-a7609dc7-fcd1-4f83-8d42-e84abf52ed96.png)
