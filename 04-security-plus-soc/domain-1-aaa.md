### AAA framework
When you try to login to a network or system, the first security process that you will meet is this AAA framework.

## Authentication
This is the step that check are you the right person to login to this sytem as you said. It is normally ask for the password or other authentication factor.

## Authorization
This is about checking about which access rights you have. 

## Accounting 
Accounting is about the audit like who logged in, when, what action they took and when they logged off. These kind of logs can be used to reconstruct in the future (eg. incident investigation or forensics).

Before these AAA framework, the "Identication" process came first when is check about who you are mostly by the username.

# VPN and AAA server
When the user is trying to login to the internal system by external internet from VPN concentrator, how it works in the background:
- user enter the username and password by VPN software from their computer. And then it will reach to the VPN concentrator.
- But the VPN concentrator doesn't have the authentication details so it is going to connect to the AAA server.
- AAA server check their authentication and permission and for those who have the right can enter into the system and use the network.

# Device trust and Digital Certificates
In large organization, it is important to know exactly which devices are connected to the network. But these credentials can be compromised or stolen if an attacker takes over th device. So they use the Digitally signed certificate  instead.
- a certificate does not contain a username and password  
- a Certificate Authority(CA) issues the certificate and signs it with its digital signature
When the user connect via VPN, not only the username/password but also the device certificate is checked. If a user connects from an external device without a valid certificate, access to the network is denied.


- Reference : Professor Messer
