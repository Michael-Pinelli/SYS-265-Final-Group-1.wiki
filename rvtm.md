<<[Back to main page](https://github.com/Michael-Pinelli/SYS-265-Final-Group-1/wiki)

# RVTM

| Requirements | Description | Test |
| --- | --- | --- |
| 1 | Redundant AD using Two Systems. Should be able to turn off 1 and still access AD and login via domain | 1 |
| 2 | DHCP Should be redundant, take one down and demonstrate that the other fills in for the vacant DHCP server | 2 |
| 3 | Demonstrate that your Ansible Controller can come in contact with other systems on the network and interact with them | 3 |
| 4 | Deploy an application via Ansible to Util system | [4](#Test-4---Deploy-an-application-via-Ansible-to-Util-system) |
| 5 | AD infrastructure, show that MGMT1, DC1, DC2, DFS1, DFS2 are joined to a domain + a linux system  | 5 |
| 6 | AD security Group, Linux-Admins, members of this group should be able to sudo to root on one of the Linux Systems | 6 |
| 7 | Install Docker and application of choice onto docker device | 7 |
| 8 | Create GPO that allows remote desktop connections between workstations | 8 |
| 9 | Create GPO that forces wallpaper to Workstations 1, 2, and MGMT1 | 9 |
| 10 | Create GPO that shares Profiles and Home Directories to a DFS share | 10 |
| 11 | Use Ansible to install an APT package | [11](#Test-11---Use-Ansible-to-install-an-APT-package) |
| 12 | Use Ansible to install a Yum package | [12](#Test-12---Use-Ansible-to-install-a-Yum-package) |
| 13 | Use Ansible to add a new Linux local user can be an SSH user or passwordless | [13](#Test-13---Use-Ansible-to-add-a-new-Linux-local-user-can-be-an-SSH-user-or-passwordless) |
| 14 | Use Ansible to add a new Windows Domain User | [14](#Test-14---Use-Ansible-to-add-a-new-Windows-Domain-User) |

## Test 1

Start by shutting off one of the DC servers, and proceed to log onto a workstation. 
![](https://i.imgur.com/jKi7yeD.png)
The picture shows not only are we still connected to the Domain, but that DC1 is offline but DC2 is still accessable


The next picture shows us on MGMT1, still able to access AD functions despite DC1 being offline, thus proving DC2 is still available and performing.
![](https://i.imgur.com/O9NXCTL.png)

## Test 2

Start by shutting off one of the a DHCP server. In our network we had our DC servers networked to 10.0.5.5 and 10.0.5.6. In the below picture we shut off DC1, 10.0.5.5, and demonstrate it's offline with a ping. We proceed to release our IP and obtain a new one within our paramaters, showing DC2, 10.0.5.6, is working.
![](https://i.imgur.com/0I8O8MY.png)


## Test 3



## Test 4 - Deploy an application via Ansible to Util system
* mgmt2 deploy nginx via ansible to Util system

```sudo ansible-playbook -i inventory.txt roles/nginx.yml```

![](https://i.imgur.com/7OZIm5T.png)

## Test 5
Below are Picture examples of the requested machines linked to a singular domain
![](https://i.imgur.com/72Lv3G6.png)
![](https://i.imgur.com/fzqBRrY.png)
![](https://i.imgur.com/POT6gCc.png)
![](https://i.imgur.com/4X5Zdfh.png)
![](https://i.imgur.com/3QDtlqA.png)

## Test 6


## Test 7
Below are picture examples of Docker being installed on the requested machine, and Wordpress running on the device
![](https://i.imgur.com/zYs8xuL.png)
![](https://i.imgur.com/tpydCcU.png)

## Test 8



## Test 9


## Test 10

## Test 11 - Use Ansible to install an APT package 
* mgmt2 install packages on ubuntu

```sudo ansible-playbook -i inventory.txt roles/apt.yml```

![](https://i.imgur.com/A8VrLYv.png)

## Test 12 - Use Ansible to install a Yum package
* mgmt2 install packages on centos 

```sudo ansible-playbook -i inventory.txt roles/yum.yml```

![](https://i.imgur.com/mp9btv6.png)

## Test 13 - Use Ansible to add a new Linux local user can be an SSH user or passwordless
* mgmt2 add a local user via ansible

```sudo ansible-playbook -i inventory.txt roles/newuser_ubuntu.yml```

![](https://i.imgur.com/Fqb8T6K.png)

## Test 14 - Use Ansible to add a new Windows Domain User
* mgmt2 add a domain user to final.local via ansible

```sudo ansible-playbook -i inventory.txt roles/newuser_domain.yml```

![](https://i.imgur.com/4Qqofn8.png)