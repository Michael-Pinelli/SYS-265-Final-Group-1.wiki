## DHCP1 & DHCP2

### Creating new users
1. In root account

```useradd deployer```

(This is what we named our accounts for ansible)

```passwd deployer```

(Choose your password/Make sure they are the same for ansibles sake)

```usermod -aG wheel deployer```

(Adds deployer to sudo user/wheel group)

### Networking
1. In root account (For simplicity)

```nmtui```
1. Select "Edit a connection"
1. Select your network adapter
1. For IPv4 Configuration choose Manual
1. Set your IPs (We used 10.0.5.30-31/24)
1. Gateway (10.0.5.2)
1. DNS Server (10.0.5.5)
1. Domain (final.local)
1. Select "OK"
1. Select "Back"
1. Select "Activate a connection"
1. Deactivate then re-activate your network adapter
1. Select "Back"
1. Select "OK"

### Setting Up Ansible
1. Create a file named ansible in /etc/sudoers.d/
2. Inside put the following: 

```deployer             ALL=(ALL)             NOPASSWD: ALL```

(This allows deployer to elevate without a password)

---------------------------------------------------------------------------------------------------------------------------------------------------------

## DHCP Linux Redundancy
1. Install dhcp server: 
```yum install dhcp```
1. In /etc/dhcp/dhcpd.conf enter the following configuations:
2. For DHCP1: 
```
#
# DHCP Server Configuation File
# see /usr/share/doc/dhcp*/dhcpd.conf.example
# see dhcpd.conf(5) man page
#
subnet 10.0.5.0 netmask 255.255.255.0 {
        option routers 10.0.5.2;
        option subnet-mask 255.255.255.0;
        option domain-name "final.local";
        option domain-name-servers 10.0.5.6;
        range 10.0.5.110 10.0.5.149;
}
```
3. For DHCP2:
```
#
# DHCP Server Configuation File
# see /usr/share/doc/dhcp*/dhcpd.conf.example
# see dhcpd.conf(5) man page
#
subnet 10.0.5.0 netmask 255.255.255.0 {
        option routers 10.0.5.2;
        option subnet-mask 255.255.255.0;
        option domain-name "final.local";
        option domain-name-servers 10.0.5.5;
        range 10.0.5.110 10.0.5.149;
}
```
4. Restart DHCP server on both systems: 
```systemctl restart dhcp```
5. https://linuxconfig.org/what-is-dhcp-and-how-to-configure-dhcp-server-in-linux
6. https://www.youtube.com/watch?v=fyG9t01_3Oc