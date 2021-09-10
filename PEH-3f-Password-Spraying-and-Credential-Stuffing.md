Breach-parse
Weleakinfo
foxy proxy

# Credential stuffing
Injecting breached account credentials in the hopes for an account takeover

Breached credentials get dumped online, a tool can be used to search through the dumps and can be used to try to log into online accounts.

![image](https://user-images.githubusercontent.com/8808090/132919171-21954e20-aa21-4ae9-ad5a-2599405ea1bd.png)

## Credential Stuffing using BurpeSuite
* First navigate yourself to the target website
* Go to the sign in page
* Enable Burpesuit proxe
* Attempt to sign in and intercept in Burpesuite
* You will see the below image.
* Right click and send to Intruder (A tool that allows us to Credential Stuff)

![image](https://user-images.githubusercontent.com/8808090/132920014-2eca78b5-5577-473a-b577-226353443437.png)

* In Intruder go to positions and clear all default positions
* highlight the email and password fields and add as parameters
* There are different attack types
  * Most common is Sniper (one param) 
  * Pitchfork (2 params)

![image](https://user-images.githubusercontent.com/8808090/132920192-45610ca6-1a55-4b7d-bf4d-b90332e792d1.png)

* In the payloads tab, you will now see a dropdown for payload sets (params you selected) and you can add your username list and password list to each param respectively

![image](https://user-images.githubusercontent.com/8808090/132920304-395a09e4-fbd9-468c-8655-e2872416211f.png)
![image](https://user-images.githubusercontent.com/8808090/132920316-cea38b21-df96-43b4-91ba-e2cce86cc462.png)

* In the options tab you can add items to grep against from the response, this can be used to identify what is on the page, such as a "unable to login" message.

![image](https://user-images.githubusercontent.com/8808090/132920669-3982309a-4036-40be-8ca8-9700323afd46.png)

* When commencing the attack a we can see the status code (always check for status code changes)
* The payload size (a significant change in size can mean a login) 
* We can also see the response and request at the bottom, we can see the raw html and js code or a preview of the response.
* Any items we add to the grep is added as a column and ticked if a match is found.

![image](https://user-images.githubusercontent.com/8808090/132920836-0d5966c8-f873-4075-ab25-517132323a47.png)

# Password spraying
Using known usernames without knowing a known password.

The only downside, you are mostly attacking AD accounts and so you may possibly lock accounts out. If you're performing a pentest you want to ensure you don't lock users out.

The process is the same, except instead of 2 params, you would only have 1 param for the username and 1 word list of usernames, Then for the password you could type common passwords in and run the attack. Wait a while before running the same attack so you don't lock users out.

# FYI
Credential stuffing and Password spraying are the most common ways to break into a service.