# Week 4 - Containerization with Docker

### PRE LAB CONFIGURATION:

<img width="747" height="498" alt="{A13117B5-0671-4EE0-895D-767AE0DCFCC7}" src="https://github.com/user-attachments/assets/0975cd9d-37a2-4cfd-b73f-f0b2cf2a5ec3" />

### `New VM: docker01`
* IP Address: 10.0.5.12
* Hostname: docker01-kerry

### Change your directory to /etc/netplan

<img width="292" height="40" alt="{529927CC-0226-462D-AC16-90CF7023F857}" src="https://github.com/user-attachments/assets/a682f11f-755d-48b2-a837-ade47fb39054" />

### Edit the file 00-installer-config.yaml using nano OR vim
* REMEMBER TO ADD `sudo` OR IT WILL NOT WRITE

<img width="548" height="22" alt="{D2BDAC7C-C6DF-4ACC-BC6D-9636E4182DAE}" src="https://github.com/user-attachments/assets/ec615b44-c76c-4c2b-a5a0-d77483a62e9d" />

### What is needed in `00-installer-config.yaml`

<img width="784" height="288" alt="{478F6D1A-9585-42FF-85B8-09393379E9B0}" src="https://github.com/user-attachments/assets/5af84eee-9b9d-4d13-a183-240ef23c5cc6" />

### To apply the netplan and to confirm no errors

<img width="911" height="224" alt="{7EE0A2AB-BD85-48AB-9A57-087A099356E4}" src="https://github.com/user-attachments/assets/4fcc2338-4dbe-4559-8974-ea9f86ee2313" />

> Note: I had to run `sudo chmod 600 /etc/netplan/*.yaml` for netplan to apply as the permissions for the .yaml was "too open". Basically it only gives the file owner the rights to read and write to it (Owner - 6 (4r + 2w), Group - 0, Other - 0)


### To change the hostname, nano into /etc/hostname

<img width="469" height="29" alt="{F0E198D3-D179-46E9-B77F-6186EDBC6F19}" src="https://github.com/user-attachments/assets/e9d7e997-1d0f-40c2-838e-0c64c103aff6" />

<img width="161" height="40" alt="{BFEE8D81-A9CD-4FF3-9823-EA8791F47BA2}" src="https://github.com/user-attachments/assets/ae6b23b1-defc-470f-95c8-a51d878c566b" />

### To add a sudo user, `adduser` will be used instead of useradd. This allows a home directory to be established.

<img width="583" height="354" alt="{A96B7ECB-9E32-46B9-B5C3-148ED5BB0461}" src="https://github.com/user-attachments/assets/9ad5418b-f08c-40cb-999c-677f42c23aa3" />

* How to check groups: run `id xxxx`

<img width="523" height="62" alt="{15AC4C7F-8471-4D05-89DB-4086A64F8FA1}" src="https://github.com/user-attachments/assets/227791b0-a5b5-4f5d-8ab1-02ec361dfd72" />

* Add newly created user to "adm" group: run `sudo usermod -aG adm xxxx`

<img width="611" height="74" alt="{2E47351A-892E-4546-B44A-A8CC6CE8D0C0}" src="https://github.com/user-attachments/assets/c5dd8d76-8aeb-4370-ae84-e86a55773dfc" />

### Adding `sudo` to newly created user:

* Run `sudo usermod -aG sudo kerry`

<img width="443" height="40" alt="{3C8C58FB-4DF7-42B8-AF32-F4B4DE777951}" src="https://github.com/user-attachments/assets/217c7870-0fae-4384-b337-fbeca1a6103f" />

<img width="677" height="64" alt="{04A5D498-51D3-44F2-8BE6-4A3BA14D7026}" src="https://github.com/user-attachments/assets/9908202b-d4b5-48a7-9bf2-40a0bb182582" />

* Run `su - xxxx`

<img width="293" height="64" alt="{DAD519BE-4A25-4677-8EEA-7296794EAC1E}" src="https://github.com/user-attachments/assets/9d6c9ab2-85ed-4477-bc68-39da11ee18cd" />

### Update `cloud.cfg` to save new hostname

* Run `sudo nano /etc/cloud/cloud.cfg`
* Set `preserve_hostname` to `true`
* Save file
* Reboot system using `sudo reboot`

<img width="393" height="44" alt="{EF7ED308-066F-4A1C-B802-22BD93931983}" src="https://github.com/user-attachments/assets/65183fd8-1b04-4209-ad4c-f640c6902283" />

<img width="770" height="262" alt="{9BFE16D7-3A82-4ADE-A10B-03A1D1623886}" src="https://github.com/user-attachments/assets/027c2ec4-34f9-4000-b0c2-09f4acfabc0c" />

### Disable the SSH Root Login

* Run `nano /etc/ssh/sshd_config`
* PermitRootLogin `prohibit-password` OR `yes` to `no`
* Save and reset service
  * sudo service ssh restart

<img width="470" height="27" alt="{336704D6-AF16-4206-A448-7F085B6C9B19}" src="https://github.com/user-attachments/assets/6cff8ad4-79f6-4d3d-bb75-b75f9a6bf9d8" />

<img width="215" height="130" alt="{5A77B321-B221-4ADC-BF69-0EA8A9426104}" src="https://github.com/user-attachments/assets/0fcb12f7-ddd5-4aff-a9f5-6d7290803ae8" />

<img width="778" height="351" alt="{9CE29724-DAE5-49C2-891D-EBC8B272CFB7}" src="https://github.com/user-attachments/assets/1c9cdd7a-0be7-4247-8114-4571a854cc7e" />

### Adding Docker VM to the DNS

* Add both forward and reverse lookup zones

<img width="604" height="35" alt="{3DEE8A74-E5E4-413B-8C13-DA9220C697B7}" src="https://github.com/user-attachments/assets/c33af108-18da-48c1-b0b9-8140b0336b94" />

<img width="623" height="29" alt="{F4089F69-CA1D-4946-8242-D0164C46724E}" src="https://github.com/user-attachments/assets/346ffa81-132d-4e0c-9293-ae3d41bf2af9" />

### Deliverable 1.  Screenshot showing PuTTY or PowerShell SSH session from mgmt01 (use hostname, not IP address).  Elevate to root using `sudo -i` and within the session, ping champlain.edu. 

<img width="775" height="822" alt="{795C0E20-F9A7-4D77-AC91-F1062A181460}" src="https://github.com/user-attachments/assets/f17319bf-2203-4eb9-8926-6a76a082d0b9" />

## Installing Docker

> Source I used for [Ubuntu 24.04 Noble](https://cloudspinx.com/install-and-use-docker-on-ubuntu-noble-numbat/)

* To check the version, run `lsb_release -a`

<img width="302" height="121" alt="{FEAEA39A-52CD-47DC-AA84-3EFB47095B12}" src="https://github.com/user-attachments/assets/38ad4672-81b8-45d5-83eb-e14118cc58dc" />

* Update existing list of packages

<img width="343" height="69" alt="{86B6F007-7FB0-460F-A036-FBD18D127942}" src="https://github.com/user-attachments/assets/38460155-0502-485f-9170-96ec211443ef" />

* Install prereq packages that let apt use packages over HTTPS

* Added GPG key for the official Docker repository to your system

* Added the Docker repository to APT sources; this will also update our packages database with Docker packages from the newly added repo

* Make sure you are about to install from Docker Repo! Do not install from default Ubuntu repo

* Output should look like this! 



