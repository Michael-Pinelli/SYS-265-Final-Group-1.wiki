| Requirements | Description | Test |
| --- | --- | --- |
| 1 | Redundant AD using Two Systems. Should be able to turn off 1 and still access AD and login via domain | 1 |
| 2 | DHCP Should be redundant, take one down and demonstrate that the other fills in for the vacant DHCP server | 2 |
| 3 | Demonstrate that your Ansible Controller can come in contact with other systems on the network and interact with them | 3 |
| 4 | Deploy an application via Ansible to Util system | 4 |
| 5 | AD infrastructure, show that MGMT1, DC1, DC2, DFS1, DFS2 are joined to a domain + a linux system  | 5 |
| 6 | AD security Group, Linux-Admins, members of this group should be able to sudo to root on one of the Linux Systems | 6 |
| 7 | Install Docker and application of choice onto docker device | 7 |
| 8 | Create GPO that allows remote desktop connections between workstations | 8 |
| 9 | Create GPO that forces wallpaper to Workstations 1, 2, and MGMT1 | 9 |
| 10 | Create GPO that shares Profiles and Home Directories to a DFS share | 10 |
| 11 | Use Ansible to install an APT package | 11 |
| 12 | Use Ansible to install a Yum package | 12 |
| 13 | Use Ansible to add a new Linux local user can be an SSH user or passwordless | 13 |
| 14 | Use Ansible to add a new Windows Domain User | 14 |