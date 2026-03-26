# Week 6 - Automation with Ansible

## Your Proxmox Environment

### Networking
* controller : 10.0.5.90
* ansible1 : 10.0.5.91
* ansible2 : 10.0.5.92 

### Linux Accounts

* On Controller, create a named sud user (your name) & another sudo user named 'deployer'
* On ansible1 and ansible2, create a sudo user named 'deployer'
* All deployer passwords should be the same

***

## `Controller Setup`

### Needed Items:
* IP Addr - 10.0.5.90/24
* Gateway: 10.0.5.2
* DNS Server: 10.0.5.5
* Domain: kerry.local
* Add Foward and Reverse Records to DNS

<img width="941" height="563" alt="image" src="https://github.com/user-attachments/assets/1d4da94c-74e1-46c9-9b74-34646aae1075" />


