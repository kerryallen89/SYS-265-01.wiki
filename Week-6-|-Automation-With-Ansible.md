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

````
cd /etc/netplan
sudo nano 50-cloud-init-yaml
````
<img width="1136" height="549" alt="image" src="https://github.com/user-attachments/assets/ef1a8df1-49b0-4107-a0d9-f26659ca5fa9" />

* Run `sudo netplan apply`
* Change hostname to controller-kerry by running `sudo nano /etc/hostname` then changing `ubuntu` to `controller-kerry`

### Adding sudo user kerry by running
````
sudo adduser kerry
sudo usermod -aG adm kerry
id kerry
````
<img width="890" height="631" alt="image" src="https://github.com/user-attachments/assets/38069857-827d-4779-9b72-0f1cccc1ded4" />

### Adding sudo user deployer by running
````
sudo adduser deployer
sudo usermod -aG adm deployer
id deployer
````
<img width="958" height="649" alt="image" src="https://github.com/user-attachments/assets/14b55d5f-fa00-4683-863b-e8c945bf2e2a" />

### Adding sudo to both kerry and deployer
````
sudo usermod -aG sudo kerry
sudo usermod -aG sudo deployer
````
### Update Cloud.cfg to save new hostname
````
su - kerry/deployer
sudo nano /etc/cloud/cloud.cfg
````
<img width="882" height="172" alt="image" src="https://github.com/user-attachments/assets/2e865a99-b62f-451d-80c0-4cdd60d7c8c8" />

<img width="905" height="77" alt="image" src="https://github.com/user-attachments/assets/ea60dfe9-48d2-46d3-b227-e4d9fc54ae25" />

<img width="869" height="176" alt="image" src="https://github.com/user-attachments/assets/dce17f2f-ee32-4d89-8e15-f55fe6c750f0" />

<img width="915" height="74" alt="image" src="https://github.com/user-attachments/assets/c5b46f2e-4fa3-4b5b-bdb6-cd2a1c2a6430" />

* Run `sudo reboot` for changes to be made

### Disable SSH root Login.
````
sudo nano /etc/ssh/sshd_config
sudo service ssh restart
sudo service ssh start
````
<img width="812" height="39" alt="image" src="https://github.com/user-attachments/assets/a9676db5-b53e-466c-bb06-508fe990a031" />

<img width="808" height="58" alt="image" src="https://github.com/user-attachments/assets/d21bc874-51c2-47e6-9c74-30cc3204bb98" />

## `Ansible01 setup`
* IP Addr - 10.0.5.91/24
* Gateway - 10.0.5.2
* DNS Server - 10.0.5.5
* Domain - kerry.local

<img width="949" height="566" alt="image" src="https://github.com/user-attachments/assets/588c1197-2d62-4d1d-ba1b-50d2c89a37bd" />

### Settings connections and hostname

````
sudo nmtui
````
<img width="879" height="378" alt="image" src="https://github.com/user-attachments/assets/905fb251-92bd-46a7-a64a-ccf7d33e7ccd" />

<img width="753" height="298" alt="image" src="https://github.com/user-attachments/assets/ea7332b7-0df3-43c1-87d8-e722967ed0fe" />

* Restart network

````
sudo systemctl restart NetworkManager
````

* Adding deployer to sudo user
````
useradd deployer
passwd deployer
usermod -aG wheel deployer
````
* Installing Nano (Better Editor)
````
sudo yum install nano
````

### Disabling Root SSH
````
sudo -i
nano /etc/ssh/sshd_config
systemctl restart sshd
systemctl start sshd
````
<img width="253" height="135" alt="image" src="https://github.com/user-attachments/assets/6fc9adb0-522f-4f45-a88a-668eac1f963a" />

<img width="709" height="87" alt="image" src="https://github.com/user-attachments/assets/31a324e9-a057-467f-85b0-a3f3481e8ae5" />

### Adding to DNS

<img width="819" height="55" alt="image" src="https://github.com/user-attachments/assets/ca4d12d8-a4e7-4f96-8abd-6b6460d290c4" />

<img width="812" height="40" alt="image" src="https://github.com/user-attachments/assets/233e9e63-eb32-4b4b-b9c1-4d1bb03e973a" />

***

## `Ansible02 Setup`

* IP addr - 10.0.5.92/24
* Gateway - 10.0.5.2
* DNS Server - 10.0.5.5
* Domain: kerry.local
* Create a sudo user named `deployer` 

<img width="946" height="562" alt="image" src="https://github.com/user-attachments/assets/4c17ae34-8ef8-418e-bd7c-ec74948ede47" />

````
sudo nmtui
````
 
<img width="922" height="409" alt="image" src="https://github.com/user-attachments/assets/bfd43d0e-3b2c-4129-84a3-055f7077536b" />

<img width="648" height="391" alt="image" src="https://github.com/user-attachments/assets/9c9e41dc-42bc-4659-80e4-d15824800787" />

### Restart the Network

````
systemctl restart NetworkManager
systemctl status NetworkManager
````
### Adding the deployer sudo user
````
useradd deployer
passwd deployer
usermod -aG wheel deployer
````
### Disabling Root SSH
````
sudo -i
nano /etc/ssh/sshd_config
systemctl restart sshd
systemctl start sshd
````

### Adding Ansible02 to DNS

<img width="805" height="34" alt="image" src="https://github.com/user-attachments/assets/aad61517-17ac-4384-bf87-934a7e3af5a1" />

<img width="804" height="35" alt="image" src="https://github.com/user-attachments/assets/45dce359-c0f7-4682-8b6c-99ad33221674" />








