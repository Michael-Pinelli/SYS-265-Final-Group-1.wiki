## MGMT

### Adding a Domain user
1. On Server Manager --> Active Directory Users and Computers --> Drop down local domain --> Right click Users --> New --> User --> Enter all the information --> Next --> Enter your password and select password never expires --> Next --> Finish
2. Select Users --> Find the newly created user --> Right click --> Add to a group -->  Enter in the text box "Domain Admins" for administrator role or "Domain Users" for a normal user group --> Press "Check Names" --> Press "OK"
3. You have successfully added a domain user

### Setting Up Redundant ADDS and DNS
1. On Server Manager --> Manage --> Add Roles and Features --> Next --> Role-based or feature-based Installation, Press Next
2. Select DC2, Press Next
3. For Server Roles select "Active Directory Domain Services" and "DNS Server" (If a new window pops up, Select Add Features) Press Next
4. Press Next 2 times
5. Press Install
6. A new window will pop up --> Select "Add a domain controller to an existing domain", Under domain enter your domain name (Ours is final.local), then click Change and enter a domain administrator credentials, Then Press Install
7. On the next page, make sure " Domain Name System (DNS) server" and "Global Catalog (GC)" are selected, Site name "Default-First-Site-Name", Enter in a password and confirm it by typing it again below, Then Press Next 2 times
8. On the Additional Options tab, Select Replicate from: Your first DC server (Ours is DC1), Then Press Next
9. Press Next
10. Press Next
11. Press Install
12. Restart if not restarted automatically
13. On Server Manager --> Active Directory Users and Computers --> Drop down the your local domains tab --> Click on "Domain Controllers" and make sure they are both shown
14. On Server Manager --> Active Directory Sites and Services --> Sites --> Default-Site-First-Name --> Servers --> Expand both domain controllers
15. Under DC2 --> Right click settings --> All Tasks --> Check Replication Topology --> You should get a pop up stating to refresh the containers
16. Click on the settings under DC2 --> Right click <automatically generated> --> Replicate Now --> A new pop up should come up showing it successfully replicated
17. Congrats you are finished

### Enabling OpenSSH for Ansible
1. Check to make sure that OpenSSH is running:
2. Go to your search bar and search for services.msc and press enter
3. Next find OpenSSH SSH Server and Make sure it is running, if not start it
4. Open a powershell window and enter the following command to make powershell your default shell:

```Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true```

```New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force```

---------------------------------------------------------------------------------------------------------------------------------------------------------

## GPO

1. Install the Group Policy Management Tools to MGMT01
2. Navigate to 'Tools' in the Server Management GUI, and select 'Group Policy Management'

---------------------------------------------------------------------------------------------------------------------------------------------------------


## Enable Remote Desktop

1. Inside the Group Policy Management GUI, navigate down the forest of the domain and find the 'Default Domain Policy'. Right click and select Edit
2. Find Computer Configuration >> Policy >> Administrative Templates >> Windows Component >> Remote Desktop Services >> Remote Desktop Host >> Connections.
3. Locate and Enable 'Allow Users to connect remotely by using Remote Desktop Services'

---------------------------------------------------------------------------------------------------------------------------------------------------------


## Force Wallpaper

1. Inside the Group Policy Management GUI, navigate down the forest of the domain and find the 'Default Domain Policy'. Right click and select Edit
2. Find User Configuration >> Administrative Templates >> Desktop
3. Locate and edit 'Desktop Wallpaper' to suit the necessary Wallpaper for the network, Ensure that your PNG is stored in the proper Share so it can distribute to the other networks. 

---------------------------------------------------------------------------------------------------------------------------------------------------------


## User Movement Group Policy
1. Inside the Group Policy Management GUI, navigate down the forest of the domain and find the 'Default Domain Policy'. Right click and select Edit
2. Find Computer Configuration >> Administrative Templates >> System >> User Profiles >> Set User Home Folder. 
3. Properly address the options so that data automatically moves here, as well as is stored there.