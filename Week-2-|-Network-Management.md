# Week 2 - Network Management

### Setting up Web01-kerry

* IP address is `10.0.5.200/24`
* Gateway is `10.0.5.2`
* DNS Server is `10.0.5.5` 
* Search Domain is `kerry.local`
* Hostname is `web01-kerry`

<img width="603" height="315" alt="image" src="https://github.com/user-attachments/assets/19cdb8b4-c4cc-4454-a1c6-b76135868391" />

* Make sure network adapter is on **LAN**

### Disable Root SSH:

*  Disable remote root ssh access within the PermitRootLogin no flag in /etc/ssh/sshd_config file.
*  Use the command nano /etc/ssh/sshd_config
> Need to Install Nano? Run `sudo dnf install nano`

<img width="203" height="95" alt="image" src="https://github.com/user-attachments/assets/f6b974cd-b5e3-461d-8287-266b030e899a" />

Now start SSH:

<img width="743" height="309" alt="image" src="https://github.com/user-attachments/assets/8bb8ab52-c96d-468d-974e-b3c68828a20e" />

**Added to the DNS Server with both Forward and Reverse Lookup Zones:**

<img width="554" height="21" alt="image" src="https://github.com/user-attachments/assets/bec2a08d-d1f5-42b3-a62e-7a9d916b3342" />

<img width="548" height="24" alt="image" src="https://github.com/user-attachments/assets/668784e7-68b1-4696-8467-543eed0c555c" />

***

### Configuring fw01's SNMP Service

Figure out how to `enable` SNMP services on pfSense. Fill out the SNMP Daemon settings, and pay attention to the community string. Make sure to Bind SNMP to the LAN interface. Use your name for the System Contact.

* Go onto Wks01-kerry
* Go to fw01-kerry's pfsense through Google Chrome
* Login with username as Admin and my own password

Then follow the steps below:

<img width="494" height="47" alt="image" src="https://github.com/user-attachments/assets/f9a888e1-2a84-4a34-9e2e-655046775009" />

<img width="73" height="27" alt="image" src="https://github.com/user-attachments/assets/8746f827-c9a4-479f-9342-4667db3abd81" />

<img width="607" height="443" alt="image" src="https://github.com/user-attachments/assets/dd2e846d-fc3f-43ff-9d9f-ba1efd155cf2" />

<img width="577" height="182" alt="image" src="https://github.com/user-attachments/assets/42aec91e-0bb9-4cde-b237-463f862e376c" />

This is how you restart the SNMP service:

<img width="943" height="57" alt="image" src="https://github.com/user-attachments/assets/6ef46c93-5d13-4773-93b2-bf7aa8317521" />

***

### Configuring Nmon01-kerry

<img width="607" height="256" alt="image" src="https://github.com/user-attachments/assets/eaa277f2-c7f2-4586-a411-ddc821f5a8e5" />

* IP address: 10.0.5.11/24
* Gateway: 10.0.5.2
* DNS: 10.0.5.5
* Domain: kerry.local
* Hostname: nmon01-kerry
> Install Nano with `sudo dnf install nano`
* Disable Root SSH by doing `nano /etc/ssh/sshd_config`
* Replacing `yes` with `no` on the `PermitRootLogin` line

**Add to DNS Server:**
* Both Forward and Reverse Lookup Zones

<img width="563" height="25" alt="image" src="https://github.com/user-attachments/assets/3e3ed1bc-18bc-4c1b-b29f-e2db06140828" />

<img width="548" height="22" alt="image" src="https://github.com/user-attachments/assets/dd6ff7f0-ae9c-406f-bd8b-908909dc7b2b" />

**SSH from MGMT01-kerry**
* Disable IE Enhanced Security Configuration
* Note: PowerShell SSH is somewhat newer, and you may experience occasional keyboard issues. If this is the case, move to PuTTY. To pull down PuTTY from the internet, you will want to disable IE Enhanced Security Configuration on Server Manager.

<img width="999" height="307" alt="image" src="https://github.com/user-attachments/assets/b1bfe6d1-962e-41b6-a1b4-60eca08601cc" />

**Downloading PuTTY onto the Mgmt01-kerry VM**

* Access the Internet via Microsoft Edge -> Can be accessed in the Start Menu on Windows 11.

<img width="1131" height="575" alt="image" src="https://github.com/user-attachments/assets/9eecba37-a9d5-4173-86e9-7705b497cc9a" />

**Using PuTTy to access Nmon01-kerry**

<img width="467" height="113" alt="image" src="https://github.com/user-attachments/assets/708479c5-aa20-4572-8dfd-68f11cd29038" />

### Install and Test SNMP Client on nmon01-kerry

<img width="685" height="361" alt="image" src="https://github.com/user-attachments/assets/50e05d0e-714d-4de7-b920-5a22abfe21ae" />

### Deliverable 1.  Take a screenshot of the output that shows some SNMP values from fw01 (note the nslookup to make sure of the hostname). 

<img width="777" height="184" alt="image" src="https://github.com/user-attachments/assets/822125de-6340-4e66-a25f-f4189192037a" />

### Install SNMPD (a SNMP Server) on Web01-kerry:

By now you should be remotely managing your Linux systems from MGMT01 via PuTTY or Powershell/SSH and a named sudo account.

Go to web01-kerry VIA PuTTy:

<img width="411" height="109" alt="image" src="https://github.com/user-attachments/assets/e038c59d-5690-4c77-9155-2c9904a150bd" />

<img width="702" height="305" alt="image" src="https://github.com/user-attachments/assets/ef577076-cccc-42b0-9b44-cfbe9ea1ba08" />

The default snmp configuration does not suit our purpose. Make a backup copy of /etc/snmp/snmpd.conf and create a new/blank version.
* Edit your new snmpd.conf to reflect the following contents (these should be the only four lines in the file)

**Make a copy of the file first**

<img width="514" height="69" alt="image" src="https://github.com/user-attachments/assets/3723aa89-40b8-468e-9d36-bd0f3d2159e1" />

* Copying contents of one file into another is shown here on [SuperUser](https://superuser.com/questions/548447/copying-from-one-file-to-another-using-nano-editor)
* This can be done easier with `sudo cp snmpd.conf snmpd_copy.conf` and then removing the previous `snmpd.conf` by doing `sudo rm snmpd.conf` and then remaking it by running `sudo nano snmpd.conf`. 

**Contents of new snmpd.conf:**

<img width="429" height="147" alt="image" src="https://github.com/user-attachments/assets/295b20e8-b687-4ba4-b8d8-6b5e92964178" />

**Exit out of snmp and then enable and start the snmpd service**

<img width="453" height="94" alt="image" src="https://github.com/user-attachments/assets/256bba0a-a316-4d2d-b023-c6c2122fe525" />

**Check the status of snmpd service to see if its active**

<img width="829" height="483" alt="image" src="https://github.com/user-attachments/assets/d61235e7-b2fa-4152-b550-524987ba9669" />

**Allow port 161/udp on the snmp service through the firewall permanently**

<img width="619" height="155" alt="image" src="https://github.com/user-attachments/assets/a8067db7-34e5-4e49-b484-624050947c09" />

**From Nmon01-kerry, query Web01-kerry**

<img width="685" height="98" alt="image" src="https://github.com/user-attachments/assets/b10cbd2b-5417-4eff-b67a-f3f2722c4c36" />

### Deliverable 2.  Provide the output from the following command run on nmon01.

<img width="665" height="679" alt="image" src="https://github.com/user-attachments/assets/edde8fe7-d03d-4be9-905d-c7028d0b3aca" />

<img width="470" height="71" alt="image" src="https://github.com/user-attachments/assets/972f7fdc-836d-4128-9b3b-9951e310cdbe" />

> 
### Installing SNMP Services on Ad01-kerry

**Go to Server Manager on Mgmt01-kerry**

<img width="1159" height="244" alt="image" src="https://github.com/user-attachments/assets/f28f2ed8-caf7-4c84-b25f-1908842f4558" />

* **Make sure when installing the features, to have the server selection be `ad01-kerry.kerry.local` and nothing is changing other than one thing in features.**

<img width="750" height="401" alt="image" src="https://github.com/user-attachments/assets/7e3d9839-17a3-4b9c-afbc-8a65c9d0c126" />

<img width="753" height="257" alt="image" src="https://github.com/user-attachments/assets/a587aff5-352f-4a19-88d5-d5a00ab72e73" />

<img width="476" height="138" alt="image" src="https://github.com/user-attachments/assets/febb4d25-9674-404c-8312-c1d530e43378" />

> 

### Installing SNMP Tools on Mgmt01-kerry

**Stay in Server Manager on Mgmt01-kerry**

<img width="861" height="161" alt="image" src="https://github.com/user-attachments/assets/249a5dd8-8cbc-4087-87e1-787705480e9f" />

* **Make sure when installing the features, to have the server selection be `mgmt01-kerry.kerry.local` and nothing is changing other than one thing in features.**

<img width="757" height="357" alt="image" src="https://github.com/user-attachments/assets/9bf0851d-c1e3-4b9d-a1ce-81d45475f6a2" />

* When replicating Lab, don't select `SMTP Server Tools` that was a misclick on my part but it shouldn't effect the process at hand 💯 

<img width="759" height="297" alt="image" src="https://github.com/user-attachments/assets/8a208bdb-265a-4a08-8344-2f58c1e31f8c" />

> 

### Enable Remote Management on Ad01-kerry

**Remote Computer Management does not work immediately for our remote AD01 Server due to firewall restrictions as seen in the error message.**

<img width="812" height="145" alt="image" src="https://github.com/user-attachments/assets/fd7af372-e189-44bf-8a18-246f818de5f9" />

<img width="410" height="342" alt="image" src="https://github.com/user-attachments/assets/63ee5624-95ea-4fc0-8b3e-5aa52288bb90" />

> 

**We can fix this by invoking a remote PowerShell session with Ad01-kerry from Mgmt01-kerry. This is how it's done 💯**

**Change the firewall rules by enabling the "Remote Event Log Management" Firewall Group**

* To log into the admin user on Ad01-kerry, we must run PowerShell on a different user and then use the username `KERRY\Administrator` which is the mgmt01-kerry admin user
* Then log in as the admin user, we must run this command:

<img width="819" height="451" alt="image" src="https://github.com/user-attachments/assets/fe92d248-a361-4b63-ab08-e2ab7a786da8" />

<img width="814" height="193" alt="image" src="https://github.com/user-attachments/assets/fd1bea66-9e1c-4f45-80c3-cbe938047695" />

> 
**Now try entering Computer Management again**

<img width="910" height="156" alt="image" src="https://github.com/user-attachments/assets/f5f91611-d2b1-488c-9f60-b1f583e578f4" />

> 
### SNMP Service Security Properties on Ad01-kerry

<img width="796" height="660" alt="image" src="https://github.com/user-attachments/assets/ecc09b25-26c7-4c75-b08a-8fcb66627be4" />

**Edit `localhost` to `nmon01-kerry`**

<img width="400" height="540" alt="image" src="https://github.com/user-attachments/assets/bc1d2a4d-dd0c-480f-8f5f-767c82a2abf3" />

**Then add `SYS265` as an Accepted Community Name**

<img width="401" height="390" alt="image" src="https://github.com/user-attachments/assets/3e8ab0e1-d5a8-47a0-ac67-317b39831e52" />

**Then hit Apply and OK**

<img width="402" height="478" alt="image" src="https://github.com/user-attachments/assets/767c8728-02c5-4f8b-993d-c8802ff6611d" />

**Restart the service**

<img width="406" height="343" alt="image" src="https://github.com/user-attachments/assets/4805496f-8b64-4e67-9842-e250708b89a0" />

> 

### Query Ad01-kerry from Nmon01-kerry

**From nmon01, find out how much SNMP information is available. In this case, 11998 lines were returned from the SNMP query to ad01.**

<img width="606" height="49" alt="image" src="https://github.com/user-attachments/assets/b2f89ad4-e8f3-4bab-a483-f25e61453467" />

* NOTE: its `-l` not `-1` and the bottom number isn't a part of the command, I kept getting tripped up

### Deliverable 3.  Provide the output of the SNMP system values on ad01 with the following command:

<img width="650" height="165" alt="image" src="https://github.com/user-attachments/assets/943a6960-5809-4b41-b367-a42ded2933a4" />

> 

### Capturing SNMP packets Nmon01-kerry -> Web01-kerry

On web01, run [tcpdump](https://www.tcpdump.org/manpages/tcpdump.1.html) listening to your primary interface, port 161 (udp/tcp), capturing 10 packets and dumping the packets in [ASCII](https://en.wikipedia.org/wiki/ASCII) format.

<img width="295" height="70" alt="image" src="https://github.com/user-attachments/assets/6b43a49d-cab8-4675-ae31-0ae540ac7429" />

**Now we need to see if we have Tcpdump, if not we have to install it 💯**

<img width="759" height="359" alt="image" src="https://github.com/user-attachments/assets/c6fbd103-f72a-41d9-b38e-14db19ff66ac" />

<img width="631" height="81" alt="image" src="https://github.com/user-attachments/assets/a97be6d5-1e24-474a-9e20-6e5bfbea381e" />

**On nmon01-kerry, run your previous system query again Web01-kerry**

### Deliverable 4.  Provide a screenshot from the tcpdump session on web01 that shows the clear text community string.  Remember, anyone in a position to grab packets between nmon01 and the target can see this string.

<img width="980" height="287" alt="image" src="https://github.com/user-attachments/assets/6356bdb9-5231-4454-ba36-e65145f5cdb2" />

**How I got this to work:**
* Firstly, you have to have **BOTH** PuTTy Instances open (Web01-kerry and Nmon01-kerry)
* Then, run the command `sudo tcpdump -i ens18 port 161 -c10 -AAA` in the web01-kerry terminal
* After that, you run the command `snmpwalk -Os -c SYS265 -v2c Web01-kerry system` in the Nmon01-kerry PuTTy terminal

Would look something like this 💯 

<img width="687" height="212" alt="image" src="https://github.com/user-attachments/assets/06263d12-6158-4e6b-93ea-ee6e1dd3891c" />

<img width="1137" height="329" alt="image" src="https://github.com/user-attachments/assets/cd01850a-8e37-416c-83ac-d676cb625e9f" />
