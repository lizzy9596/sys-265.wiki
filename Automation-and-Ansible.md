# Automation with Ansible
💡 Systems Administration 1 featured a very short introduction to Automation of Linux Administration using Ansible.  We will extend this in Systems Administration 2, to include more advanced topics as well as the inclusion of Windows.  We will control our heterogeneous server environment using Ansible on Ubuntu. (from lab)

## Prerequisetes
Please power down and say goodbye to web, nmon, and docker.

## Parts
* [Networking](https://github.com/lizzy9596/sys-265/wiki/Automation-and-Ansible#networking)
   * [Controller](https://github.com/lizzy9596/sys-265/wiki/Automation-and-Ansible#controller)
   * [Ansible 1](https://github.com/lizzy9596/sys-265/wiki/Automation-and-Ansible#ansible-1)
   * [Ansible 2](https://github.com/lizzy9596/sys-265/wiki/Automation-and-Ansible#ansible-2)
* [Installing ansible](https://github.com/lizzy9596/sys-265/wiki/Automation-and-Ansible#installing-ansible)
* [Adjusting Sudoers](https://github.com/lizzy9596/sys-265/wiki/Automation-and-Ansible#adjusting-sudoers)
* [RSA Keypairs](https://github.com/lizzy9596/sys-265/wiki/Automation-and-Ansible#RSA-keypair)
* [First Run](https://github.com/lizzy9596/sys-265/wiki/Automation-and-Ansible#First-Run)
* [Webmin Install](https://github.com/lizzy9596/sys-265/wiki/Automation-and-Ansible#webmin-playbook-installation)
* [Ansible Galaxy](https://github.com/lizzy9596/sys-265/wiki/Automation-and-Ansible#Ansible-Galaxy)
* [Preparing mgmt](https://github.com/lizzy9596/sys-265/wiki/Automation-and-Ansible#preparing-mgmt01-for-ansible)
* [Preparing wks01](https://github.com/lizzy9596/sys-265/wiki/Automation-and-Ansible#preparing-wks01)
* [Win-choclatey](https://github.com/lizzy9596/sys-265/wiki/Automation-and-Ansible#software-deployment-using-win_chocolatey)

## Networking
To start we have three new VMs, they are on the LAN. Not joined to AD.

###  Controller

To start I configured the netplan with `nano /etc/netplan/00-installer-config.yaml` After I applied the netplan

![image](https://github.com/user-attachments/assets/59e716ab-447b-4c38-9172-ba20a10530f8)

Next I set the hostname using `sudo hostnamectl set-hostname controller-elizabeth`. I made my sudo user Elizabeth with `sudo add user elizabeth` and `sudo add Elizabeth sudo`. After I made another sudo user called deployer. 

After editing hostname I opened /etc/cloud/cloud.cfg to make sure hostname will not be changed 

![image](https://github.com/user-attachments/assets/453446d1-b714-4a33-a013-723d2f8d7337)

I needed to make sure that I can ssh into conroller to start I did `sudo nano /etc/ssh/sshd_config` and changed PermitRootLogin

![image](https://github.com/user-attachments/assets/2010c6f0-c6f2-4758-b465-c96e36b511d5)


###  Ansible 1
To start I opened nmtui and configured as followed:

![image](https://github.com/user-attachments/assets/789e9ce0-3287-49d8-a298-4cdc6aff3743)

I changed the hostname to ansible01-elizabeth and created a sudo user called deployer using: `sudo useradd deployer`, `passwd deployer` and `usermod -aG wheel deployer`.

###  Ansible 2
Following the same proccess as above I configured with the IP address 10.0.5.92 and hostname ansible02-elizabeth instead. 

## Installing Ansible
To start I installed ansible using `sudo apt install ansible sshpass python3-paramiko` 
![image](https://github.com/user-attachments/assets/06396f30-1a49-4608-80eb-ddf27cdfe4c9)

## Adjusting Sudoers
To start I created the directory  /etc/sudoers.d/sys265 in all three new systems.

I then added the following to each. The following line allows the deployer sudo user to elevate without a password. 

![image](https://github.com/user-attachments/assets/3f36fc7c-f25b-4bf1-b855-65d31ca0cfcc)

## RSA keypair

Next, as deployer on controller, create an RSA keypair with a passphrase protected private key and using ssh-copy-id, add deployer@controller's public key to the deployer accounts on ansible01 and ansible02.

I started as deployer on controller, with creating the keys with `ssh-keygen`. I then copied the key to my two ansible boxes with `ssh-copy-id  -i ~/.ssh/id_rsa.pub deployer@ansible01-elizabeth`. (Replacing ansible01 with 2). I then started the agent with `ssh-add -t 14400` to adjust the time.

Now I'm able to ssh without a password. 

![image](https://github.com/user-attachments/assets/8ff2bd7b-e629-4818-affc-19d18f7a80b1)

## First Run
Setup the following directory hierarchy and inventory file on controller-yourname.  The assumption is that ansible1-yourname and ansible2-yourname resolve via DNS.  Run the first ansible ping. (from lab)

```bash
pwd
mkdir -p ansible/roles
cd ansible/
echo ansible1-hermione >> inventory.txt
echo ansible2-hermione >> inventory.txt
cat inventory.txt
ansible all -m ping -i inventory.txt
```
Output of last command:

![image](https://github.com/user-attachments/assets/e5d5685f-0d74-4589-8381-ca168d919539)

Try a few ad-hoc operating system commands similar to the use of id below:

![image](https://github.com/user-attachments/assets/85492f4d-65b7-4085-baa6-702d39f0ac60)

Next I updated my inventory to categorize ansible02 host by type.  Then tested ping against just the hosts under the [webmin] tag.

![image](https://github.com/user-attachments/assets/44319ceb-5430-442f-8cc4-4fd99563a429)

## Webmin Playbook Installation
Ansible Galaxy is similar to Docker Hub, and contains a rich set of Ansible scripts.  We are going to use a relatively simple script that installs an administration tool on Rocky server.

```
ansible-galaxy install semuadmin.webmin -p roles
ls roles/
```
Next I configured the inventory so that ansible02 is in the webmin group.  Created a playbook called webmin.yml within the roles directory that has the displayed content: 

![image](https://github.com/user-attachments/assets/574c6420-ae43-4f64-91b2-9609e022724b)

The playbook didn't work so I used one from a fellow student created by Matt Compton. 
Link: https://git.goober.cloud/matt/sys265-ansible/src/branch/main/webmin.yml



```
---
- name: Install Webmin on CentOS
  hosts: webmin
  become: yes
  tasks:
    - name: Install required packages
      yum:
        name:
          - wget
          - perl
          - perl-Net-SSLeay
          - openssl
          - perl-Encode-Detect
          - perl-Data-Dumper
        state: present

    - name: Download Webmin RPM
      get_url:
        url: http://www.webmin.com/download/rpm/webmin-current.rpm
        dest: /tmp/webmin-current.rpm

    - name: Install Webmin
      yum:
        name: /tmp/webmin-current.rpm
        state: present
        disable_gpg_check: yes

    - name: Add fireall rule
      firewalld:
        port: 10000/tcp
        permanent: true
        state: enabled

    - name: ReStart firewall Service
      service:
        name: firewalld
        state: restarted
        enabled: yes

    - name: Start Webmin Service
      service:
        name: webmin
        state: started
        enabled: yes
```

To install I ran ansible-playbook -i inventory.txt roles/webmin.yml.
I was able to login to it with root. HTTP://ansible02-elizabeth.elizabeth.elizabeth.local:10000.

![image](https://github.com/user-attachments/assets/de7cb881-3f9f-4759-905a-aab7f66ccd09)

## Ansible Galaxy

To start, I had to look at the ansible website: galaxy.ansible.com. I was having some issues and decided to follow a classmates documentation on this step ( [Lily Poulits techjournal](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/wiki/Lab%E2%80%9006#ansible-galaxy) ).

First I got rid of ansible02 in inventory.txt(for deliverable 7).
 
![image](https://github.com/user-attachments/assets/47d1f66c-5ca7-46ac-9900-893933fbaf9f)

Next I needed to install a Ansible role. `ansible-galaxy role install allanroque.deploy_apache_server`

In the roles directory I created a new file apache.yml and added:

![image](https://github.com/user-attachments/assets/d76b3513-3d13-45eb-85e2-61f46e47b525)

I deployed the role successfully using.: `ansible-playbook -i inventory.txt roles/apache.yml`.

![image](https://github.com/user-attachments/assets/b1d5943a-b7fc-4afc-9aef-8e642a3b689d)

## Preparing MGMT01 for Ansible

After having issues trying to install openssh I had to change the Windows Update to automatic in services. After I was able to install with `Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0`. 

After I was able to!

Next I needed to update the inventory file to add a new group called windows with mgmt1-elizabeth as the host in that group. I edited the inventory file as shown.

![image](https://github.com/user-attachments/assets/24f82e45-2062-4a54-a936-0e4759f08845)

Successful win_ping 
![image](https://github.com/user-attachments/assets/f017e303-4385-45d0-acf1-3bde5788f372)

## Preparing wks01
Now I needed to prepare workstation for ssh.
I did the same configuration as below but had difficukties. Heres how I troubleshooted:

* Added a Firewall rule by going to firewall defender and adding port 22 as a rule.
* Changed the Windows SSH default command line, with `New-ItemProperty -Path "HKLM:\SOFTWARE\OpenSSH" -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force` ([source](https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh-server-configuration))
* SSH into wks01 before I did the ansible 

## Software deployment using win_chocolatey
Construct a new playbook within the roles directory called windows_software.yml.  This is a simple playbook that uses built-in ansible functionality as opposed to a downloaded role.  The list of tasks below will use a module called [win_chocolatey](https://chocolatey.org/) which is a package manager for Windows similar to apt-get or yum that is becoming more popular in enterprises. (from Lab)

Playbook:
![image](https://github.com/user-attachments/assets/2c1b75f6-4426-4c25-b5e8-138434e058ca)

Had this error:
![image](https://github.com/user-attachments/assets/3bc2dc2b-7e07-4255-bd14-a0df879c3ff9)

Troubleshooting:
* Downloaded choclatey on each system from the website https://chocolatey.org/install
* Spelling errors in the playbook
* Restarting the systems


