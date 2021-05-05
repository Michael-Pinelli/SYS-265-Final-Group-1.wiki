## DFS1 & DFS2

1. Login and change password of admin user, record password as needed.
2. Start up 'sconfig' by punching in the name into the command line
3. locate Network settings and dive into the option (8 by default)
4. Swap IP to in-network address, use the proper Netmask, assign DNS server AND Default Gateway to Firewall
5. Repeat for 2nd DFS unit.
7. Access DFS1 unit and open Sconfig again if not already on. Select option 1, input 'D' for domain, input the full name of the domain, and if your wifi configuration is correct you should get a request to use an administrative account for that domain. Input the Username and Password for DFS 1. Done correctly, you will get a prompt to rename before you restart. Take the time to rename DFS1 to follow after DFS's naming convention, and restart. This will complete the setup process.
8. Repeat for DFS2