# Lab 5 - Git and Linux SSH Script

You should already have a git repository, though it may only contain your tech journal wiki. You will add configurations, source files and scripts to your repository to make it far more useful in this class and beyond.

💣 Sensitive information such as passwords + SSH Private Keys are frequently exposed by inattentive repository owners. Anything other than sample, non-production passwords should not be used or documented. Private keys should also be left out of even private repositories. #SecOps

## `Part 1.  GIT`

Install git on docker01

````
sudo apt-get install git
````

### Cloning my Github!

* My repo is https://github.com/kerryallen89/SYS-265-01 

<img width="647" height="213" alt="image" src="https://github.com/user-attachments/assets/d6a6fafa-1efb-4742-a4b7-657ad5ec271c" />

### Creating a Directory Structure

* If you haven't done so already, create a directory structure within your local repository that is organized to capture your configuration information.

<img width="386" height="153" alt="{8324ACF5-1179-4E21-AC2B-4835171A36E4}" src="https://github.com/user-attachments/assets/c7c34d29-9980-4076-90a0-f322897aa9c9" />

* Only information in here are small sentences I created for testing purposes, as I don't want to mess with my README.md as this is the structure of my Github Repo.

### Add, Commit, and Push

* 💡Replace the example username and email with your own.

<img width="674" height="283" alt="{F9BD023D-B4A7-47CE-98CB-4E817EAD0594}" src="https://github.com/user-attachments/assets/7450544c-d465-4515-ba0d-966bc0677297" />

<img width="809" height="229" alt="{987952F2-4D3E-48A6-8D31-FFA5EB0D193E}" src="https://github.com/user-attachments/assets/cb244b27-56d2-4c2b-a9df-1359740c3687" />

***

## HOW TO FIX `Git push` NOT WORKING!

### We need to use personal access keys, as password access has been disabled.

````
git remote -v
````

Steps:
* Find settings in personal GitHub
* Find Developer Settings
* Personal access tokens > Tokens (classic)
* Fill in scopes (Do all except repository deletion)
* Save (should be found back in the Tokens (classic) section)

To edit the URL to include **YOUR** username and **YOUR** token

````
git remote set-url origin https://`USERNAME`:`TOKEN`@github.com/`USERNAME`/`REPOSITORY`
````

<img width="1272" height="69" alt="{99B150F9-3324-4DC7-BB09-4DA3189AED2E}" src="https://github.com/user-attachments/assets/81e14380-a900-4545-9a2b-8474bc917bc1" />

### Now you're able to add and push the files into your repository!

````
git add .

git push
````

<img width="603" height="289" alt="{89258A26-61A7-4FE9-89B9-280780E3D961}" src="https://github.com/user-attachments/assets/8ebd518a-b725-4f5e-835b-bd63899f1789" />

## `Deliverable 1.  A screenshot similar to the following that shows the configuration files (not your wiki) added to your github site.  Note how the README.md is displayed`

* Since I have a custom [README.md](http://readme.md/) already created, I will add a second image displaying the content of docker01.txt

<img width="1912" height="726" alt="{5732C599-E52D-470F-9509-D3A39B468912}" src="https://github.com/user-attachments/assets/c1027e9a-7195-42c9-92b7-23bd807d2127" />

<img width="943" height="364" alt="{DE27C937-C622-4B3A-A748-03CC68B22C1F}" src="https://github.com/user-attachments/assets/3fe9e705-d93c-4de0-b32d-024ecf93ce92" />

## Git Clone

### Once pushed, you can always recover files deleted locally by doing a Git checkout.  Delete the README.md file from the local repo on docker01.

## `Deliverable 2.  Provide a screenshot similar to the one above`

<img width="486" height="130" alt="{3A92F07E-74F8-4FDD-AA2F-44B22ADD5354}" src="https://github.com/user-attachments/assets/4f0d0190-835e-419f-a3bc-8201365b9e85" />

## Git on Windows

### Install the 64-bit version of Git on mgmt01 using defaults

<img width="752" height="451" alt="{5E6672FB-5FF3-4FCB-874C-9384E182271B}" src="https://github.com/user-attachments/assets/323d6660-205f-4d09-bbe4-24556a8c6040" />

## Clone your repo on mgmt01

### Find and execute git-bash, and then clone your repo in much the same way as you did on docker01.

<img width="775" height="309" alt="{EBB6A20F-C140-4ACC-83D1-8CF496201A89}" src="https://github.com/user-attachments/assets/373c368f-8c9f-4616-9c67-b1b9ab5442a4" />

## Modify your repo 

### Create a mgmt01 directory with a README.md file with some arbitrary content.

* `cd ~/Desktop/SYS-265-01` (or your own repo name)

* Check hostname -> `hostname`

* `mkdir mgmt01`

* `cd mgmt01`

* `echo hostname >> docker01.txt` (THIS IS DIFFERENT FOR YOU! I AM USING THIS FILE AS I ALREADY HAVE A PRE-EXISTING README.md)

<img width="522" height="275" alt="{7A8E5836-4FB8-4544-BC4C-E59085A67C85}" src="https://github.com/user-attachments/assets/61b26dbf-4581-4b43-bf09-7f997ebb8e51" />

* `git add .`

* `git commit -m "updated docker01.txt"`

<img width="807" height="324" alt="{64B27091-CA33-4844-9F9A-4222D466A7FD}" src="https://github.com/user-attachments/assets/2f7c57a9-3d5e-43dc-840c-ce383799d7b7" />

* `git push`

<img width="613" height="213" alt="{7F2617A3-5811-4033-9859-9CC4CBFE065C}" src="https://github.com/user-attachments/assets/6a55a94d-cadf-4e7b-8df0-f77e896aeb71" />

### You may notice that Git is caching your credentials on Windows.  It also grabs your username and assumes an email.

## `Deliverable 3.  Screenshot similar to the one below`

<img width="947" height="358" alt="{6B72006E-228B-4A7E-9F0A-2EF4A0726F2E}" src="https://github.com/user-attachments/assets/d83492ca-2d82-4a90-9581-2a385f234758" />

### Oops ... the intent was to put the actual hostname in the README file.  Figure out the correct use of echo to make that happen.  

* `echo $(hostname) >> docker01.txt` (once again not your actual file, this is mine for reasons stated above)

## `Deliverable 4.  Re-commit with the comment, “oops”, and push.  Provide a screenshot similar to the one below.`

<img width="945" height="361" alt="{7C5B237E-3C7B-4FAF-8A39-F317DE5F5311}" src="https://github.com/user-attachments/assets/dea12c00-5b06-4e33-9555-206d5ed08114" />

## Git Pull

### Now the local repository on docker01 is out of sync with the online version because of the push from mgmt01 that is not reflected in the local repo on docker01.  Let's sort that out.

## `Deliverable 5.  Provide a screenshot similar to the one below, that shows README.md being pulled.`

<img width="600" height="369" alt="{1E2228DF-B949-4AD2-9350-08EC7DE272AD}" src="https://github.com/user-attachments/assets/56b9fa8a-1ead-4c0f-826c-23c27d0d95c4" />

## `Part 2: Hardening SSH`

### Clone your tech journal to web01.  You will need to install Git.

### Let's organize our local repository a bit and then push the changes up to Github.  We are going to create a few directories and a shell script called secure-ssh.sh

***

### Install Git and Clone Repo

````
sudo yum install git
sudo git clone https://USERNAME:TOKEN@github.com/USERNAME/REPOSITORY
````
<img width="742" height="151" alt="{2FD9C7F5-7A79-46C5-8FB3-3431A8CAFD7C}" src="https://github.com/user-attachments/assets/d9896244-21b5-4a12-b851-77a4434022ee" />

<img width="1075" height="152" alt="{A77CBC40-8794-4F7F-9A39-13F41FF21E5C}" src="https://github.com/user-attachments/assets/c584e00c-5e61-4af4-9ecc-9fb6541e9c90" />

<img width="562" height="152" alt="{807B8453-6FD3-409B-841D-41F60283D55B}" src="https://github.com/user-attachments/assets/29155887-e7fd-4c5a-8491-fc587c0ed384" />

### Then Add, Commit, and Push (with sudo)

<img width="624" height="450" alt="{D416D9B0-E492-4DD8-9E58-2B839FDE303F}" src="https://github.com/user-attachments/assets/1c643921-b2b0-4a68-b4a6-e6bc7257f557" />

***

## `Deliverable 6.  Provide a screenshot that shows your submitted secure-ssh.sh file`

<img width="936" height="358" alt="{D68344E1-F60C-4177-B50D-7F086EA7C559}" src="https://github.com/user-attachments/assets/5e3b73cd-088f-415f-b3e2-9774cfebec80" />

<img width="937" height="464" alt="{041DDD7D-0E1F-4B60-94CA-D1B268ECA56B}" src="https://github.com/user-attachments/assets/374e776d-6d62-4db7-a28a-23dc31089307" />

***

## `RSA Keypair`

### Create an RSA Keypair on web01, with no passphrase required.  Copy the PUBLIC key to the local repo, see the last two lines.

### 💣Note: If I see a private key in your repo, then you will get a 0 on this assignment.

### Make sure to be in the /linux/public-keys directory!

````
ssh-keygen -t rsa -C "sys265"
sudo cp ~/.ssh/id_rsa.pub .
````
<img width="524" height="413" alt="{1E6B5AAB-98C2-4DD9-B9C9-73F82E35A1BA}" src="https://github.com/user-attachments/assets/b30d11c1-1a62-42bd-bde6-03d4830efc5b" />

### Now add, commit and push your web01 modifications.

<img width="666" height="449" alt="{FF70CCC1-A051-4842-8945-8A40CC1E4673}" src="https://github.com/user-attachments/assets/15d8ae12-8fae-49ea-b69b-2302774164f6" />

## `Deliverable 7. Provide a screenshot similar to the one below that shows your public key on github.`

<img width="939" height="363" alt="{CBF964C4-C56D-4235-BAC5-DD3E568185F0}" src="https://github.com/user-attachments/assets/ee2cf0f6-079f-41b3-8411-86717c8946fd" />

<img width="944" height="375" alt="{FA992838-F1D0-41C3-8B8E-4BF28CFDD69E}" src="https://github.com/user-attachments/assets/96d32cb9-345f-418e-a232-dc58b983676b" />

***

## `Hardening Script`

### On Docker01, pull to synchronize your repo!

````
cd SYS-265-01
git pull
````
<img width="597" height="281" alt="{5AA00080-6BE6-4B1C-B1AC-F7734C64060E}" src="https://github.com/user-attachments/assets/5dfbc579-49e3-44d9-8ac9-2ce82bbe1636" />

### The following screenshot shows the manual creation of a user that can only login via RSA Private Key. You are going to need to figure out how to create such a user using a script. In this case, SYS265 is the created user.

* Note: This is also done in Docker!

````
sudo useradd -m -d /home/sys265 -s /bin/bash sys265

sudo mkdir /home/sys265/.ssh

sudo cp linux/public-keys/id_rsa.pub /home/sys265/.ssh/authorized_keys

sudo chmod 700 /home/sys265/.ssh

sudo chmod 600 /home/sys265/.ssh/authorized_keys

sudo chown -R sys265:sys265 /home/sys265/.ssh
````

## `Deliverable 8.  Provide a screenshot, showing the passwordless login.`

<img width="657" height="457" alt="{A4AF4D71-32A6-4DF4-B968-1E93D5DB5FC8}" src="https://github.com/user-attachments/assets/8aab597e-3973-4c58-94e8-00a7aa478162" />

<img width="565" height="317" alt="{00438A3C-A16B-484C-81B9-2DFB7DF5CC3D}" src="https://github.com/user-attachments/assets/0b76273e-8e8d-498c-b0bd-e4e339693c0f" />

## Modify your secure-ssh.sh script to do the following:

### Using a passed parameter for username such as ./secure-ssh.sh testuser12, create a passwordless user such that the user with the associated private key on web01 can login without password

Root should `not` be able to login (see the "PermitRootLogin setting in sshd_conf).  Note, docker01 is Ubuntu and this is already the case. For this lab, you get a pass on this.  Were this a CentOS/Rocky server, you would need to fix that.

***

## `Deliverable 9.  Cat the script syntax, show a test running of your script on docker01, and the passwordless ssh login from web01 (similar to above).`

### `Syntax of Script`

<img width="658" height="553" alt="{164F6EFE-37E4-411C-AD4D-E1BDC17640BB}" src="https://github.com/user-attachments/assets/8ad0bfc1-333a-4221-a0ff-d1fa78cc3cba" />

### `Testing the Script + Passwordless login from Web01`

<img width="677" height="748" alt="{98505DC1-7DB2-4DED-B4D8-5FD5D752D9BC}" src="https://github.com/user-attachments/assets/27bdbde4-291e-4452-9476-fb0be89f5036" />

## `Script Can Be Found In This Repo's Code!`