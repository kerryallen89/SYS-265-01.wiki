# Lab 00: Routing and Windows

Our goal is to build a realistic server environment consisting of a routed network (LAN and WAN) as well as introduce Server 2019 Desktop and Core and the systems required to manage them.

### Network Architecture:

<img width="340" height="474" alt="{397072A9-E61F-4E87-8637-1182FF1DC880}" src="https://github.com/user-attachments/assets/863e5f90-4039-4ca4-9653-0b6aa3cb26e6" />

### **Setting up fw01-kerry**

**Virtual Network Config**

<img width="777" height="448" alt="image" src="https://github.com/user-attachments/assets/c02ec8e4-b43a-4cc3-a542-f7fc67b882c6" />

Note: for changes to take effect, restart VM even before initial boot

**Initial Config**

<img width="1149" height="638" alt="image" src="https://github.com/user-attachments/assets/14274ec7-1843-4dbe-af40-5304918e8ba7" />

This screenshot shows my IP configurations in addition to a successful ping to google.com in fw01-kerry

* WAN address is 10.0.17.100/24

* LAN address is 10.0.5.2/24

* IPv4 upstream gateway address is 10.0.17.2/24 for WAN

### **Setting up wks01-kerry**

**Virtual Network Config**

<img width="641" height="518" alt="image" src="https://github.com/user-attachments/assets/77b4eb45-9bfd-49cb-9404-69cadd3fe164" />

**Open Account System Settings**

* Press the Windows Key, then type in __lusrmgr.msc__

* Open the __users__ folder and add a new local user (-loc at the end)

<img width="943" height="557" alt="image" src="https://github.com/user-attachments/assets/f72321cd-b74b-432c-8912-8c8b80d124b8" />

**Adding Account to local admin's group**

* Go to properties on new user

* under __Member Of__, add user to group shown below:

<img width="581" height="519" alt="image" src="https://github.com/user-attachments/assets/c7b1e3a0-ff43-4002-8d07-8325757f03f9" />

* **DON'T FORGET TO PRESS APPLY!**

* Note: to change computer name, follow these steps...

1. Open File Explorer and right click on “This PC”
2. Click “Properties” and then click on “Change Settings”
3. Click "Change" next to "To rename this computer..."
4. Then type: WKS01-kerry (different for everyone)
5. Check "firstname" to your real first name

### **Connecting to the network**

**How to input network information**

1. Go to Control Panel
2. Click on "Network & Internet"
3. Click on "Network and Sharing Center"
4. Click on "Ethernet0" next to Connections
5. Click on Properties
6. Click on "Internet Protocol Version 4 (TCP/IPv4)"

Settings should look like this:

<img width="394" height="453" alt="image" src="https://github.com/user-attachments/assets/6d4c67f2-bf15-46a4-9f64-682e50d65fd1" />

### **Configuring PfSense**

<img width="936" height="502" alt="image" src="https://github.com/user-attachments/assets/b30308eb-1d47-4def-aee8-b960ce6dbce9" />

* **hostname: fw01-yourfirstname**
* **domain: yourfirstname.local**
* **primary DNS server: 8.8.8.8**
* **uncheck block RFC1918 private networks (Step 4)**

**Proof of Connection:**

<img width="713" height="593" alt="image" src="https://github.com/user-attachments/assets/d578cc29-8046-4374-8c44-bc6a506509c6" />

### **Setting up ad01-kerry: Server Core**

**Virtual Network Config**

<img width="638" height="520" alt="image" src="https://github.com/user-attachments/assets/22c3767a-928b-41ff-ad4c-dd1e7480e4ee" />

**Initial Config**

<img width="472" height="84" alt="image" src="https://github.com/user-attachments/assets/2d063f9f-a457-4673-8697-f202be42a3e8" />

* **IP: 10.0.5.5**
* **Netmask: 255.255.255.0**
* **Gateway: 10.0.5.2**
* **Preferred DNS: 10.0.5.2**

<img width="449" height="134" alt="image" src="https://github.com/user-attachments/assets/edb64de8-a9e7-4451-8d88-9e2eab8907de" />

* **New Computer name: ad01-kerry**

**After restart, __sconfig__ should look like this:**

<img width="679" height="432" alt="image" src="https://github.com/user-attachments/assets/44c53a5e-da38-434b-b76b-c9d4b3738967" />

<img width="653" height="168" alt="image" src="https://github.com/user-attachments/assets/c7b0ef1d-afb7-465c-ad4f-a0f4e855b4e7" />

### **Installing AD on Server Core**

<img width="742" height="133" alt="image" src="https://github.com/user-attachments/assets/73bb4ecc-968d-4ca1-9926-c744c7fa3fc5" />

**Then install the Forest with the following command:**

<img width="923" height="208" alt="image" src="https://github.com/user-attachments/assets/9c216b94-3cf1-4328-8bdc-9efa5f1c3c74" />

**After Reset**

<img width="563" height="110" alt="image" src="https://github.com/user-attachments/assets/b458e4f5-0806-40e3-b146-9633e72d658e" />

### **Setting up mgmt01-kerry**

**Virtual Network Config**

<img width="669" height="511" alt="image" src="https://github.com/user-attachments/assets/f3e0fb5c-1bde-4141-a148-83a5a55a39e8" />

**Initial Config**

<img width="487" height="547" alt="image" src="https://github.com/user-attachments/assets/e3d482e7-99e5-4888-8fb6-82838e969c13" />

To connect Mgmt01-kerry to my domain, you can go into CMD and type in the command **sconfig** to pull up the server configuration options:

<img width="683" height="448" alt="image" src="https://github.com/user-attachments/assets/c9daebf1-f228-44ea-9024-d8fcbccb9219" />

Go into the settings to change the Domain to your domain which you configured on AD01, which for me is **kerry.local,** and then enter the password for that Administrator account. 

It will then show a successful switch to your local domain, after a force restart:

<img width="697" height="473" alt="image" src="https://github.com/user-attachments/assets/2e3de1e4-3004-40c6-a9ee-68a7e96dc48f" />

**Installing Features on Mgmt01-kerry:**

> Where I [referenced](https://learn.microsoft.com/en-us/troubleshoot/windows-server/system-management-components/remote-server-administration-tools) how to do it

* `control panel`
* `programs`
* `Turn windows features on or off`

<img width="781" height="203" alt="image" src="https://github.com/user-attachments/assets/d348a2dd-1b5f-4dc9-aeb8-d229e9f7ff5f" />

* `server manager`
* `manage`
* `add roles and features`

<img width="612" height="456" alt="image" src="https://github.com/user-attachments/assets/641e4b4f-aef5-4901-b129-85bc079c2a99" />

**ADD THESE FEATURES ONLY**

Should look like this when done 💯 

<img width="752" height="471" alt="image" src="https://github.com/user-attachments/assets/09653beb-0d2b-445b-a5b1-1258f7eae62a" />

