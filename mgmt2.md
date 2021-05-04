## MGMT2

1. log in and jump to sudo
2. navigate to netplan, this device doesn't have any of the software that MGMT1 has and as such needs a lot more manual configuration. It's also because it's not even a windows object. (the Netplan file we are after is located in /etc/netplan/)
3. Use the command 'ls -a' to find what file exists for netplan configuration. use a text editor and insure the following details are found under the proper port.

> Disable DHCP for the time being (Set to false)

> Add under the name of the port 'addresses:' and include the ip under it

> Add the IP addresses of any DNS Servers similar to how the port was added. 

> add renderer via 'Renderer: networkd'

Example:
https://drive.google.com/file/d/1nltBQlNWnW2kTNr76Y3xHfkADTMaTg4e/view?usp=sharing

### Creating deployer
1. As root 

```adduser deployer```

```usermod -aG sudo deployer```

### Installing & Setting Up Ansible
1. Install asnible with the following command: 
```apt install ansible sshpass python3-paramiko```
2. Make sure it is installed: 
```ansible --version```
3. Creating the keypair: 
```ssh-keygen -t rsa -b 4096 -C "your_email@domain.com"```
4. Press enter to save the file to the default location
Enter a passphrase and do not forget it
5. Copy it to DHCP 1 & 2 with ssh-copy-id: 
```ssh-copy-id deployer@server_ip_address```
(Enter the deployers password)
6. Setting a time on the key for use (This will allow the key to be used for a set amount of time and will have to be renewed with the following commands after the time is up)

```eval $(ssh-agent)```

```ssh-add -t 14400```

### Adding Hosts
1. Create two new folders:

```mkdir -p ansible/roles``` 

1. Go to /ansible:

```cd ansible```

```sudo nano inventory.txt```

2. Add the following(i will use our IPs, replace with your own):

```
[centos]
10.0.5.30 ansible_ssh_user=deployer2
10.0.5.31 ansible_ssh_user=deployer2
[util]
10.0.5.150 ansible_ssh_user=champuser ansible_sudo_pass=Ch@mpl@1n!21
[ubuntu]
127.0.0.1 ansible_connection=local
[windows]
10.0.5.10
[windows:vars]
ansible_shell_type=powershell
ansible_user=administrator@final.local
ansible_password=Common2
```

### Making Ansible Playbooks
### CentOS Install Packages
1. Go to ansible/roles:

```cd ansible/roles```

2. Create a new file called yum.yml:

```sudo nano yum.yml```

3. Input the following for your playbook:

```
---
- name: CentOS Playbook
  hosts: centos
  become: true
  vars:
   packages:
   - (package you wish to install)
   - (package you wish to install)
  tasks:
   - name: Install Packages
     yum:
       name: "{{ packages }}"
       state: latest
       update_cache: true
```
4. To run this playbook make sure you are in the ansible directory:

```cd ansible```

```sudo ansible-playbook -i inventory.txt roles/yum.yml```

### Ubuntu Install Packages
1. Go to ansible/roles:

```cd ansible/roles```

2. Create a new file called apt.yml:

```sudo nano apt.yml```

3. Input the following for your playbook:

```
---
- name: Ubuntu Playbook
  hosts: ubuntu
  become: true
  vars:
   packages:
   - (package you wish to install)
   - (package you wish to install)
  tasks:
   - name: Install Packages
     apt:
       pkg: "{{ packages }}"
       state: latest
       update_cache: true
```
4. To run this playbook make sure you are in the ansible directory:

```cd ansible```

```sudo ansible-playbook -i inventory.txt roles/apt.yml```

### Creating a Local User

1. Go to ansible/roles:

```cd ansible/roles```

2. Create a new file called newuser_ubuntu.yml:

```sudo nano newuser_ubuntu.yml```

3. Input the following for your playbook:

```
---
- name: Ubuntu User Add Playbook
  hosts: ubuntu
  remote_user: deployer2
  become: true
  become_method: sudo
  gather_facts: false
  connection: ssh
  tasks:
   - name: Add User
     user:
       name: (Name of user)
       comment: "Privileged User"
       uid: 2001
       group: sudo
       append: true
       shell: /bin/bash
       generate_ssh_key: true
       ssh_key_bits: 2048
       ssh_key_file: .ssh/id_rsa
```
4. To run this playbook make sure you are in the ansible directory:

```cd ansible```

```sudo ansible-playbook -i inventory.txt roles/newuser_ubuntu.yml```

### Creating a New Windows Domain User

1. Go to ansible/roles:

```cd ansible/roles```

2. Create a new file called newuser_domain.yml:

```sudo nano newuser_domain.yml```

3. Input the following for your playbook:

```
---
- name: Work with Active Directory
  hosts: windows
  tasks:
    - name: "Create a User"
      win_domain_user:
        firstname: (Name of your choice)
        surname: (Name of your choice)
        name: (Name of your choice)
        upn: (Name of your choice)@yourdomain.local
        state: present
        fullname: (Name of your choice)
        password: (Password of your choice)
```
4. To run this playbook make sure you are in the ansible directory:

```cd ansible```

```sudo ansible-playbook -i inventory.txt roles/newuser_domain.yml```

### Simple nginx Playbook and Install
1. Go to /ansible:

```cd ansible```

1. Then use the following command to install the role:

```sudo ansible-galaxy install geerlingguy.nginx```

1. Go to ansible/roles:

```cd ansible/roles```

2. Create a new file called nginx.yml:

```sudo nano nginx.yml```

3. Input the following for your playbook:

```
- hosts: centos
  become: true
  roles:
  - geerlingguy.nginx
```

4. To run this playbook make sure you are in the ansible directory:

```cd ansible```

```sudo ansible-playbook -i inventory.txt roles/nginx.yml```