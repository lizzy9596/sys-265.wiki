# Automation with Ansible
💡 Systems Administration 1 featured a very short introduction to Automation of Linux Administration using Ansible.  We will extend this in Systems Administration 2, to include more advanced topics as well as the inclusion of Windows.  We will control our heterogeneous server environment using Ansible on Ubuntu. (from lab)

## Prerequisetes
Please power down and say goodbye to web, nmon, and docker.

## Parts
* [Networking](https://github.com/lizzy9596/sys-265/wiki/Automation-and-Ansible#networking)
   * [Controller](https://github.com/lizzy9596/sys-265/wiki/Automation-and-Ansible#controller)
   * [Ansible 1](https://github.com/lizzy9596/sys-265/wiki/Automation-and-Ansible#ansible-1)
   * [Ansible 2](https://github.com/lizzy9596/sys-265/wiki/Automation-and-Ansible#ansible-2)

## Networking
To start we have three new VMs, they are on the LAN.

###  Controller

To start I configured the netplan with `nano /etc/netplan/00-installer-config.yaml` After I applied the netplan

![image](https://github.com/user-attachments/assets/86fa3a3f-4797-4252-bd11-88ce8664dee9)

On controller, create a named sudo user (your name), & another sudo user named ‘deployer’

###  Ansible 1

###  Ansible 2
