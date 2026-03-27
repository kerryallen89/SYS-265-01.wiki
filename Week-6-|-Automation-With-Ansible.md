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

***

## `Deliverable 1.  A screenshot similar to the one below showing an SSH session from mgmt01 to controller and within that session a DNS lookup for controller against ad01, pinging ansible1, ansible2 and champlain.edu`

<img width="717" height="534" alt="image" src="https://github.com/user-attachments/assets/6b51fc0b-8e60-494f-9587-28b236090a95" />

## `Deliverable 2.  Within your ssh login as a named sudo user, use sudo su - deployer to switch to the deployer user.  Provide a screenshot similar to the one below.`

<img width="380" height="84" alt="image" src="https://github.com/user-attachments/assets/4cf78125-657a-44be-ad6c-23fe435f8265" />

***

## `Installing Ansible`

* done on root@controller-xxxx

````
sudo apt install ansible sshpass python3-paramiko
````

***

## `Deliverable 3.  Provide a screenshot similar to the one below, indicating a successful ansible installation:`

<img width="754" height="196" alt="image" src="https://github.com/user-attachments/assets/c2654cb5-5511-439d-8cf9-e6dba6d5376b" />

***

## `Create /etc/sudoers.d/sys265 on all Linux systems.`

````
cd /etc/sudoers.d
nano sys265
````

<img width="698" height="99" alt="image" src="https://github.com/user-attachments/assets/c201fc3a-2133-4566-bda0-f83f39aaa388" />

<img width="714" height="96" alt="image" src="https://github.com/user-attachments/assets/8c731bf0-b954-4c12-b34e-b8e7d1fbcb26" />

<img width="713" height="109" alt="image" src="https://github.com/user-attachments/assets/ee78de07-b4f2-4d6f-bd6c-659fa2093f5c" />

* As the deployer user on controller, create an RSA keypair with a passphrase protected private key and using ssh-copy-id, add deployer@controller's public key to the deployer accounts on ansible1 and ansible2.

````
ssh-keygen -t rsa -C "sys265"
ssh-copy-id -i ~/.ssh/id_rsa.pub deployer@ansible01-kerry
ssh-copy-id -i ~/.ssh/id_rsa.pub deployer@ansible02-kerry
````
<img width="586" height="356" alt="image" src="https://github.com/user-attachments/assets/ae082c04-4cb1-460d-8861-21ff220b14e1" />

* 💡ssh-agent allows you to decrypt your private key, in this case for 4 hours so that you only have to type your passphrase once every four hours. The eval command will test to see if ssh-agent is running, and if not, it will run it.

<img width="628" height="184" alt="image" src="https://github.com/user-attachments/assets/c2b0d26e-0aa0-45c3-8c6e-714f977331e2" />

***

## `Deliverable 4.  Demonstrate passwordless ssh with rsa authentication to both ansible1 and ansible2 from the controller. Provide a screenshot similar to the one below that shows passwordless authentication and then passwordless elevation to root on each system.`

<img width="432" height="88" alt="image" src="https://github.com/user-attachments/assets/6d743509-b173-4b1d-a6ca-e219ff3a65a0" />

<img width="512" height="111" alt="image" src="https://github.com/user-attachments/assets/18cbb04c-9eab-4ffa-92a7-9ef7b5058d30" />

***

## `First Run`

Setup the following directory hierarchy and inventory file on controller-yourname.  The assumption is that ansible1-yourname and ansible2-yourname resolve via DNS.  Run the ansible ping module.  

* In deployer@controller-xxxx, run the following:

````
pwd
mkdir -p ansible/roles
cd ansible/
echo ansible01/02-kerry >> inventory.txt
cat inventory.txt
ansible all -m ping -i inventory.txt
````

<img width="633" height="196" alt="image" src="https://github.com/user-attachments/assets/bd19c05a-28a3-404a-a216-371e823dc282" />

<img width="602" height="269" alt="image" src="https://github.com/user-attachments/assets/117aa0ba-eec3-4b55-89dc-0a18f4c26236" />

* Try a few ad-hoc operating system commands similar to the use of id below:

<img width="1066" height="99" alt="image" src="https://github.com/user-attachments/assets/49942821-5a7f-4aa4-b79e-513e2c5e38ef" />

***

## `Deliverable 5.  Provide a screenshot of one of your executed commands (not id)`

* Using the "free -m" command, which shows how much memory each VM has, alongside how much is used up and what is avilable.

````
ansible all -a "free -m" -i inventory.txt
````

<img width="652" height="176" alt="image" src="https://github.com/user-attachments/assets/79215e4b-6cfe-49a8-ae9a-bf6710f361fa" />

***

## `Update Your Inventory`

* Run the following

````
ansible webmin -m ping -i inventory.txt
````

<img width="635" height="226" alt="image" src="https://github.com/user-attachments/assets/21a1e9e0-e4b6-47d9-bf11-1822d3e0c898" />

***

## `webmin playbook installation`

* Run the following:

````
ansible-galaxy install semuadmin.webmin -p roles/
ls roles/
````
<img width="805" height="149" alt="image" src="https://github.com/user-attachments/assets/b1d905c8-5899-4225-93b8-e271c33ccad6" />

* Configure the inventory so that ansible2 is in the webmin group.  Create a playbook called webmin.yml within the roles directory that has the displayed content. Also, YAML formatting is similar to Python regarding spaced indentation style. 

<img width="472" height="290" alt="image" src="https://github.com/user-attachments/assets/cb2e88b4-c193-461f-8e39-599a51e05e58" />

***

## `Execute the Playbook`

````
cd ..
ansible-playbook -i inventory.txt roles/webmin.yml
````

<img width="1035" height="85" alt="image" src="https://github.com/user-attachments/assets/742274fb-d504-41a8-aaa7-3b8ce4b15055" />

***

## `Deliverable 6.  Provide a screenshot that shows some aspect of Webmin's logged-in interface like the one shown below:`

<img width="1128" height="681" alt="image" src="https://github.com/user-attachments/assets/eb4e76e8-6372-4243-902b-3edb5da22cba" />

***

## `Ansible Galaxy`
* Head over to galaxy.ansible.com and spend some time looking for roles that are built for your server’s OS family.

### Get rid of Ansible02-xxxx as this will only be for ansible01-xxxx

<img width="424" height="101" alt="image" src="https://github.com/user-attachments/assets/059d1768-de41-47a2-b424-9ce4d7cd3d42" />

### Add port 80 onto ansible01-xxx firewall

<img width="608" height="121" alt="image" src="https://github.com/user-attachments/assets/be9e632b-57ac-4293-99e0-3fc179301f2b" />

### Adding Roles for Apache Server

````
cd ansible/roles
ansible-galaxy role install allanroque.deploy_apache_server
````

### Creating new yml file called apache.yml
````
cd roles
nano apache.yml
````

<img width="502" height="124" alt="image" src="https://github.com/user-attachments/assets/a8321d56-b40c-49c8-b128-c442fafb2c0c" />

````
cd ..
ansible-playbook -i inventory.txt roles/apache.yml
````

***

## `Deliverable 7:  Deploy a different role to ansible1.  Provide a screenshot of your successful playbook execution.`

<img width="928" height="534" alt="image" src="https://github.com/user-attachments/assets/d39ebbb8-aab3-48b5-84a2-9a00d1c2bb9b" />

***

## `Deliverable 8:  Provide a screenshot of your new service functionality from a remote client perspective.`

<img width="1128" height="379" alt="image" src="https://github.com/user-attachments/assets/679a1725-f002-4499-b674-8e2d99f644e4" />

***

## `Windows Automation + Preparing MGMT01 for Ansible`

* Make sure OpenSSH is `RUNNING` on Mgmt01
  * All Servers > MGMT01-xxxx > Computer Management > Services and Applications > Services > OpenSSH SSH Server

* Need to Install, so I ran:
````
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType 'Automatic'
````

<img width="655" height="330" alt="image" src="https://github.com/user-attachments/assets/96f2a079-8f7a-43cb-8de1-85f165fe9a27" />

<img width="710" height="615" alt="image" src="https://github.com/user-attachments/assets/4a64b620-79a4-4324-a2f1-db585dddbe3f" />

***

## `Setting Powershell to be Default Shell for SSH`

* Run this in an elevated Powershell Instance:

````
Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true

New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
````

<img width="1138" height="343" alt="image" src="https://github.com/user-attachments/assets/42086d5f-a94e-43ca-b9ca-3ed32a8c4c0a" />

***

## `SSH into Mgmt01`

````
ssh kerry.allen-adm@kerry.local@mgmt01-kerry
````

## `Deliverable 9.  Provide a screenshot that shows a successful ssh login to a powershell prompt from controller to mgmt01 similar to the one below.`

<img width="662" height="206" alt="image" src="https://github.com/user-attachments/assets/098431db-1ab5-46f2-9b18-f7523d84ae8e" />

### Update your inventory file to add a new group called windows with mgmt01-yourname as the host in that group.  Also include the variables associated with that group [windows:vars].

<img width="421" height="154" alt="image" src="https://github.com/user-attachments/assets/668f1078-dec8-4fc9-8a96-b92aab395f77" />

## `Deliverable 10.  Provide a screenshot similar to the one below that shows a successful win_ping from controller to mgmt01.`

<img width="962" height="115" alt="image" src="https://github.com/user-attachments/assets/07efe19b-8d52-4ae0-8fcf-c08379e56eac" />

### Add wks1 to your inventory under the windows category and rerun the win_ping.  You will likely get the following common error:

<img width="446" height="168" alt="image" src="https://github.com/user-attachments/assets/7c499c95-bf73-4f49-9353-f5d6bcd107e7" />

<img width="1130" height="197" alt="image" src="https://github.com/user-attachments/assets/98fbf7e3-ae9c-4635-ac1f-5770cc8d5b01" />

### You can fix this in one of two ways.  The first would be to ssh into wks1 first and accept the key. The second would be to ignore unknown hosts and you would do so by adding the following file to the directory in which you are running your ansible commands:

<img width="396" height="91" alt="image" src="https://github.com/user-attachments/assets/49cc79a4-5770-43f2-8605-d53ce75ee49e" />

<img width="443" height="162" alt="image" src="https://github.com/user-attachments/assets/819ec331-249a-4a17-be87-7e5ef0be7d2d" />

## `TROUBLESHOOTING`

* To fix this, I got help from [Hannalore Sanokklis](https://github.com/Hsanokklis/2023-2024-Tech-journal/wiki/Automation-with-Ansible-Lab)

````
Unblock-File .\Downloads\OpenSSH-Win64.zip
Expand-Archive .\Downloads\OpenSSH-Win64.zip -DestinationPath .
Copy-Item -Recurse .\OpenSSH-Win64\ 'C:\'
&icacls C:\OpenSSH-Win64\libcrypto.dll /grant Everyone:RX
````

<img width="832" height="288" alt="image" src="https://github.com/user-attachments/assets/b602b993-8819-4f5d-93c3-ed77a0815fd7" />

````
&sc.exe config sshd start= auto
&sc.exe config ssh-agent start=auto
&sc.exe start sshd
````
<img width="593" height="245" alt="image" src="https://github.com/user-attachments/assets/4a0e3450-8b77-4d2c-895e-c4625d42d0e2" />

* Make sure Windows Defender Firewall is open for port 22

````
New-NetFirewallRule -Name sshd -DisplayName 'OpenSSH SSH Server' -Enabled True -Direction Inbound -Protocol TCP -Action Allow -LocalPort 22 Program "C:\OpenSSH\sshd.exe"
````

<img width="819" height="393" alt="image" src="https://github.com/user-attachments/assets/056c50ab-5b2a-4ad7-b17e-7bfb99306a87" />

* Set powershell to be default shell for SSH
````
Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true
New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
````
<img width="814" height="234" alt="image" src="https://github.com/user-attachments/assets/53b0c604-9a20-4bd5-ab3e-aa0e0c07417f" />

## `Deliverable 11.  Rerun the playbook with successful pings on wks1 and mgmt1 similar to the one below`

<img width="1127" height="192" alt="image" src="https://github.com/user-attachments/assets/b1b2558f-8745-4654-9cca-e1b6bcabeeae" />

* Tried getting this to work by install OpenSSH on wks01 and pairing keys. Could not get it to work and I even tried the ansible.cfg file and it didn’t work. Im going to take the L on this one and move on to the other deliverables.

***

## `Software deployment using win_chocolatey`

* 💣Bear in mind, the public chocolatey servers rate limit connections.  If you get a failure, take a break, go for a 5-mile walk, come back and try again.  Don't just repeat over and over, as you will make them mad.

* Construct a new playbook within the roles directory called windows_software.yml.  This is a simple playbook that uses built-in ansible functionality as opposed to a downloaded role.  The list of tasks below will use a module called [win_chocolatey](https://chocolatey.org/) which is a package manager for Windows similar to apt-get or yum that is becoming more popular in enterprises.

### Ansible Playbook:

<img width="521" height="162" alt="image" src="https://github.com/user-attachments/assets/875bd617-f330-4faa-9b1d-0481e343d8eb" />

* To install Chocolatey on MGMT01 and WKS01

````
Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))
````
* Run Ansible Playbook
````
cd .. (make sure in /ansible)
ansible-playbook -i inventory.txt roles/windows_software.yml -u kerry.allen-adm@kerry.local --ask-pass
````
<img width="1004" height="262" alt="image" src="https://github.com/user-attachments/assets/f988fb7e-56ce-40c6-8921-d1a78c86b9c6" />

<img width="745" height="311" alt="image" src="https://github.com/user-attachments/assets/e86392ae-3941-491e-b724-4ef0ffa2678b" />

<img width="742" height="316" alt="image" src="https://github.com/user-attachments/assets/8877cfb4-25e8-43ac-99ee-f86a7c55616a" />

***

## `Add Notepad++ to wks1 and mgmt01`
* Done without wks01 cause it didn't allow me to SSH to it

### Windows_Software.yml

<img width="675" height="211" alt="image" src="https://github.com/user-attachments/assets/332698f0-0692-452c-bc04-a428b2ded991" />

### Re-running Playbook

<img width="1002" height="237" alt="image" src="https://github.com/user-attachments/assets/96fba989-d317-4e59-aec7-876306500c2d" />

### Notepad++ Installed

<img width="638" height="310" alt="image" src="https://github.com/user-attachments/assets/c9d9a1a5-fecc-4cca-bdb3-4cc8e91ccaaf" />





