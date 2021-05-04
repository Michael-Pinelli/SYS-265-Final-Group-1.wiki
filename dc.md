## DC

1. Login and change password of admin user, record password as needed.
2. Start up 'sconfig' by punching in the name into the command line
3. locate Network settings and dive into the option (8 by default)
4. Swap IP to in-network address, use the proper Netmask, assign DNS server AND Default Gateway to Firewall
5. Repeat for 2nd DC unit.
6. On 1st DC, change hostname then create Domain. 
6.a. Hostname is Computer Name, and is an Sconfig Option(2 by default). Might require restart before you continue 
6.b. Start with command 'Powershell' to enable PowerShell usage on the DC devices, then apply the following commands

```Install-Windows Feature AD-Domain-Services -IncludeManagementTools```

```InstallADDSForest -DomainName (insert domain name here)```

Upon completion of this another restart may take place. This will automatically connect the first DC unit to the domain, but you still need to connect the 2nd.

7. Access 2nd DC unit and open Sconfig again if not already on. Select option 1, input 'D' for domain, input the full name of the domain, and if your wifi configuration is correct you should get a request to use an administrative account for that domain. Input the Username and Password for DC 1. Done correctly, you will get a prompt to rename before you restart. Take the time to rename DC2 to follow after DC1's naming convention, and restart. This will complete the setup process.