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

<img width="986" height="52" alt="image" src="https://github.com/user-attachments/assets/a13e14eb-8df5-4600-91a8-f282976e533c" />

* Added GPG key for the official Docker repository to your system + create directory for keyrings

<img width="1100" height="53" alt="image" src="https://github.com/user-attachments/assets/820916d9-1cbc-43f9-b692-00639ff41be0" />

* Added the Docker repository to APT sources; this will also update our packages database with Docker packages from the newly added repo

<img width="1012" height="72" alt="image" src="https://github.com/user-attachments/assets/a29dd934-e6f1-481c-915b-5507cad8dd38" />

* Make sure you are about to install from Docker Repo!
  * Run an update again just make sure with `sudo apt update`
  * Installing Docker Engine, run `sudo apt install docker-ce docker-ce-cli containerd.io -y`

<img width="801" height="99" alt="image" src="https://github.com/user-attachments/assets/97899849-0b46-44f6-8125-a2e30c211bef" />

* Output should look like this! 

<img width="1267" height="376" alt="image" src="https://github.com/user-attachments/assets/c91a440e-c3c1-4251-bf70-12134687a007" />

* To show the current verison of docker to make sure everything is fine, run `docker info` or `docker version`:

<img width="826" height="247" alt="image" src="https://github.com/user-attachments/assets/4816aa0b-0adb-4247-94c1-4e693f96dfd8" />

* To add your user to the `docker` group run the following commands:
  * This will allow the user to run docker commands without the need for `sudo`!

<img width="828" height="69" alt="image" src="https://github.com/user-attachments/assets/c83aa621-39f5-4445-8e91-cbe6c64a5da1" />

<img width="342" height="118" alt="image" src="https://github.com/user-attachments/assets/145ac356-caa4-46e1-a19b-dbdf8670037a" />

### Using Docker!

**Docker chains consist of the following:**

````
$ docker [option] [command] [arguments]
````

* To view all subcommands, run `docker`
* To view options for a specific command, run `docker (docker-subcommand here) --help`
* To view system-wide info about Docker, run `docker info`

### Deliverable 2.  Confirm the Docker Service is running and provide a screenshot similar to the one below:

<img width="1262" height="390" alt="image" src="https://github.com/user-attachments/assets/d67fd3ae-d942-477e-a2ac-e611a35f84f1" />

### Deliverable 3.  Confirm that your sudo user can access and print out version information using a screenshot similar to the one below

<img width="497" height="477" alt="image" src="https://github.com/user-attachments/assets/dbe214e3-5ae7-45cd-8fb4-d3e7237bd705" />

***

## `Docker Run Hello-World`

### Deliverable 4.  After running the docker hello world application as your named user & providing a screenshot similar to the one below, explain what has happened? 

<img width="650" height="387" alt="image" src="https://github.com/user-attachments/assets/deb9aa5b-ba9d-447c-bef5-79e2f4dcf21a" />

***

## `Install Docker-Compose`

### Complete Step 1 in the following [instructions](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-compose-on-ubuntu-20-04) to install docker-compose.

### How to Install Docker Compose

* The following command will download Docker Compose

<img width="1276" height="136" alt="image" src="https://github.com/user-attachments/assets/3b035315-20da-4d58-b6e2-080100787465" />

* These commands will set the correct permissions to make the `docker-compose` command executable and to verify the installation:

<img width="630" height="75" alt="image" src="https://github.com/user-attachments/assets/5a79786a-317a-4f43-9f1e-409de6f9b210" />

### Deliverable 5.  Provide a screenshot similar to the one below that shows the docker-compose version.

<img width="425" height="57" alt="image" src="https://github.com/user-attachments/assets/bc42dad6-5831-475f-a0f7-1516f5ced426" />

***

## `Hello SYS265`

The following command pulls down an Arch Linux based [docker image](https://hub.docker.com/_/archlinux), invokes it in a container, and runs /bin/echo "HELLO SYS-265 SNOWY DAYS '' before deleting the container.

### Deliverable 6.  Provide a screenshot similar to the one below showing your "Hello Message":

<img width="757" height="182" alt="image" src="https://github.com/user-attachments/assets/92b39916-d920-45ad-b7da-455a45d433a0" />

* You can list the downloaded images on docker01 via the following command.

<img width="643" height="102" alt="image" src="https://github.com/user-attachments/assets/0611dfd5-6c0c-4e38-a173-dd6777cbe625" />

*** 

## `Docker Arch Linux Container`

### The following commands will:
1. Print out the current version of Ubuntu on docker01
2. Print out the current version of docker01's linux kernel
3. Invoke a container of the stored Ubuntu image as well as an interactive bash command prompt
4. Print out the kernel being used by the Ubuntu container

### Deliverable 7.  Provide a screenshot similar to the one below and an answer to the question:  Based upon the version of kernels you see displayed within and outside of the container, what do you think is going on?

<img width="1134" height="158" alt="image" src="https://github.com/user-attachments/assets/3a63538e-459d-4d49-9dad-e5be9a204404" />

***

## `Docker Web Application`

### The following command will pull down the image, application and dependencies associated with a simple python web application.

<img width="643" height="262" alt="image" src="https://github.com/user-attachments/assets/506ea493-77db-4d93-be7d-197c26fb6d87" />

### Deliverable 8.  Research the docker run command.  What does the -d and -P mean?

* [Docker Container Run | Docker Docs](https://docs.docker.com/reference/cli/docker/container/run/)
* The docker run command is used to run newly created container images, as well as run commands inside of them. `-d` is called "Detached" mode, where the container runs in the background and independently from the terminal session. `-P` is used to display all ports from the container to random ports on the host.

***

## `Docker Networking``

### Take a look at your output, you should have a data element that looks similar to the one highlighted below, but likely not the same.

<img width="1262" height="78" alt="image" src="https://github.com/user-attachments/assets/708ecb7d-9c8a-43a4-ac07-596d1a5a3448" />
 
* We will call this “PortX” since we are rather creative.

* Docker has configured packet forwarding on your base OS.  Traffic destined to host PortX/tcp will be sent to the containerized application listening on 80/tcp.  You will need to allow the port (32770/tcp in this case) that shows up in docker ps through your firewalld.

### Some commands to help and find the port number
* `docker ps` - used to list containers
* `docker images` - list the images downloaded on docker

<img width="1259" height="117" alt="image" src="https://github.com/user-attachments/assets/ccb474c9-6618-45c9-9e00-06d1db22c185" />

* Including port 32768 as this was the one I saw was specified

### Adding new ports through the firewall on PuTTy


* [Resource to set UFW Policies on Ubuntu 24.04 Noble Numbat](https://www.cyberciti.biz/faq/how-to-set-up-ufw-firewall-on-ubuntu-24-04-lts-in-5-minutes/)
* use `ufw enable` to open ufw since its disabled
* run `sudo ufw allow` to allow the new port
* run `sudo ufw status` to check the status of the new port
* run `sudo ufw reload` to reload the ufw

<img width="638" height="168" alt="image" src="https://github.com/user-attachments/assets/00e61311-50c9-447f-bf81-0287e56d62d3" />

<img width="482" height="150" alt="image" src="https://github.com/user-attachments/assets/28452269-d063-4c3f-a83b-0efddbabb986" />

<img width="372" height="60" alt="image" src="https://github.com/user-attachments/assets/3d849a16-93ae-4b29-a543-9a719e5d3121" />

### Deliverable 9.  Screenshot showing a browsing session between mgmt01 and docker01 on the port shown in docker ps (you may have another port)

<img width="406" height="345" alt="image" src="https://github.com/user-attachments/assets/27512cc2-85c6-4fb2-bc47-ad6b0ddf8392" />

### Stop the testapp.

* This is how you remove the containers!

<img width="1136" height="121" alt="image" src="https://github.com/user-attachments/assets/df740e5f-d28b-4625-8399-4e54e3e5ea8d" />

***

## `Dockerized Wordpress`

* In this example, we will use a docker compose file (docker-compose.yml) to identify the attributes of a wordpress installation to include the operating system, software and database dependencies. We will use docker-compose (as opposed to docker run) to bring up the container.

* Parse instructions on [Quickstart: Compose and WordPress](https://github.com/docker/awesome-compose/tree/master/wordpress-mysql) to create and configure a new wordpress image.Tip: There are plenty of related sites to achieve this.

* Tip:💣Typing a docker-compose.yml file by hand can be an exercise in frustration, if this is the first time you've attempted it.  The yml markup parsing is strictly enforced by docker-compose and is very easy to get wrong. Absolutely never use a tab.  Figure out how you can copy/paste into a file.

### Get the file given in Parse Instructions on [Quickstart: Compose and WordPress](https://github.com/docker/awesome-compose/tree/master/wordpress-mysql)

<img width="1261" height="197" alt="image" src="https://github.com/user-attachments/assets/fa911541-ee4e-4728-820b-0bc9899426f8" />

### Start up docker-compose

<img width="478" height="133" alt="image" src="https://github.com/user-attachments/assets/d2dce5e8-3453-4b22-b6b1-9d1bca5d9769" />

### Check docker-compose images

<img width="1265" height="89" alt="image" src="https://github.com/user-attachments/assets/382514f0-9d66-4daf-9968-0aed8a952215" />

### Getting Into Wordpress 

<img width="216" height="34" alt="image" src="https://github.com/user-attachments/assets/6b4ae22f-0d42-4f29-9d74-9ef112638665" />

<img width="773" height="406" alt="image" src="https://github.com/user-attachments/assets/ed4adfcd-6360-4809-9baf-d4e7d1645864" />

### Deliverable 10.  Provide a screenshot showing a completed Wordpress installation that contains reference to the course and your name.  You should be accessing it by hostname and not IP address.

<img width="1281" height="859" alt="image" src="https://github.com/user-attachments/assets/869ab027-48b3-49da-b9c5-de93507d0278" />

