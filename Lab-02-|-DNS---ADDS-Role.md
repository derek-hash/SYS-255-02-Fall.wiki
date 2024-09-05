                                                                 New Powershell Commands

**nslookup** - This command performs a reverse dns query.

**ping** - This will check your connectivity by sending packets across the network and depending on how successful your pings are, shows how good your network connection is.

**whoami** - This command shows what the Domain/User you are logged into.

**hostname** - This command shows the name of the workstation you are currently on. 


***
Server Manager
The server manager is a great place to examine your local servers and create new ones. You need to install the ADDS Role, Promote the server to a domain controller, Complete a DNS error, Install DNS through the DNS Manager, Add a DNS Record, (ping fw01-derek). **Next** In DNS manager select New Host (A or AAAA name) & "create associated (PTR) record", then you need to do a reverse dns. To do this go to dns manager once in there, go to derek.local and then reverse lookup zones. Right click and do a new zone and enter 10.0.5 for the network id, and create a new PTR record. Then you need to create a named domain users on ad01 workstation and create a new user. This new user will have full admin access to the servers account. After creating the account we needed to add it to a group and change the DNS server of the account to 10.0.5.2. Then I needed to joing the WKS01 to my new domain and I went to the WKS01 pc and went to control panel -> System and security -> System. From there I clicked on system properties and changed the name/domain of the computer. I then renamed the computer and set the domain of the account to derek and I created a new password for the account as well. Lastly, I restarted my pc and when I logged back in I used the credentials of derek.aquino-adm@derek and used the password associated with it (the one I set up).