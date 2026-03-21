# Week 1 - Routing and Windows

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

### Using Server Manager on Mgmt01, add Ad01 to the list of Managed Servers:

> How to do that is [here:](https://learn.microsoft.com/en-us/windows-server/administration/server-manager/add-servers-to-server-manager)

* `add server`

<img width="347" height="229" alt="image" src="https://github.com/user-attachments/assets/9e0f4db9-3301-4e5d-bc53-f406dd40002d" />

<img width="374" height="293" alt="image" src="https://github.com/user-attachments/assets/ca049410-ab9d-44a5-82f3-f8979044cb56" />

### Creating named users:

Using `Active Directory Users and Computers`, create the following named users:
* `kerry.allen` (normal user)
* `kerry.allen-adm` (named domain user)
* Add your `-adm` account to the Domain Admins group

`local user - kerry.allen`

<img width="433" height="372" alt="image" src="https://github.com/user-attachments/assets/d09c5218-e8ac-4e8c-9986-6db23ce3a40e" />

`domain admin - kerry.allen-adm`

<img width="426" height="368" alt="image" src="https://github.com/user-attachments/assets/529ab165-4f83-413e-980c-3021d9a0aa43" />

Click `Check Names`, and then it will then ask you to enter your login:

<img width="506" height="416" alt="image" src="https://github.com/user-attachments/assets/b045475e-ba13-4bae-9536-acea3a9e98b6" />

<img width="587" height="423" alt="image" src="https://github.com/user-attachments/assets/671c7c2d-aa44-4475-b3ac-9d30560a87f9" />

<img width="459" height="246" alt="image" src="https://github.com/user-attachments/assets/f29d8152-fba4-4e7a-8a6b-8a6658039e1e" />

### DNS + Reverse and PTR in MGMT01-kerry

`DNS`

Create a Reverse Lookup Zone for the 10.0.5 network

Create an A record and PTR record for wks01-kerry

* With 10.0.5.100

Create an A record and PTR record for fw01-kerry

* With 10.0.5.2

Manually add the PTR records for ad01 and mgmt01:

* This can be done by going into the Server Manager, and then going to `DNS` and then right-clicking on `AD01-kerry` and then clicking on `DNS Manager`.

**Create a Reverse Lookup Zone for the 10.0.5 network**

<img width="341" height="306" alt="{D1F8008C-9F28-4BED-A36E-DCA89A81E3F9}" src="https://github.com/user-attachments/assets/af70317b-039b-4daa-9b40-f94b73add483" />

<img width="499" height="390" alt="{7363E7D6-512B-4636-B540-ACDAAABBE50F}" src="https://github.com/user-attachments/assets/9c15547b-b7dc-4879-883f-ee3ba961b859" />

<img width="500" height="392" alt="{C7E29A7A-8D4B-4DB9-AB81-FB7E43635997}" src="https://github.com/user-attachments/assets/33950607-e586-4b12-8e7f-821e463f2b32" />

<img width="420" height="226" alt="{BA1CA897-793C-4FE3-AA3F-D1D9C2EEADF6}" src="https://github.com/user-attachments/assets/235b16fa-3588-4c57-9c52-e326568c466b" />

**Create an A or AAAA record for wks01-kerry**

<img width="622" height="378" alt="{A1265A4B-C8D6-4EBA-93A4-786C4A288318}" src="https://github.com/user-attachments/assets/db99b852-bde4-4bb8-982c-83e38cee42e6" />

<img width="341" height="353" alt="{BFCCEC80-CC35-46DA-9501-0CA46DCE30DD}" src="https://github.com/user-attachments/assets/6c004ae1-d7a6-4a53-9d7f-cdff0fa487cf" />

<img width="700" height="237" alt="{111F8A13-69C0-4EB4-BE66-E270805378AD}" src="https://github.com/user-attachments/assets/c4dd4032-8b2e-4c76-8325-b3d848a5242a" />

**Create an A or AAAA record for fw01-kerry**

IP Address is `10.0.5.2`

<img width="742" height="281" alt="{81C8A72F-540B-4F29-B882-1EF58AD8F8AB}" src="https://github.com/user-attachments/assets/699fecf4-b0d5-4b7d-9de1-0678e6d7477d" />

**Create a PTR record for ad01-kerry and mgmt01-kerry**

For Ad01-kerry:

* Hit OK

<img width="397" height="452" alt="{E45566AD-C076-4C79-9727-B33502EA1904}" src="https://github.com/user-attachments/assets/99c3316d-1264-4306-99e5-6c740386a3a2" />

For Mgmt01-kerry:

* Hit OK

<img width="398" height="452" alt="{11E4C27B-24C8-4642-9515-9A6126D50CA2}" src="https://github.com/user-attachments/assets/943958a5-81b4-4f60-a5d2-b527f35affd7" />

**THE RESULTS, AYYY! Refresh for records to show up!** 💯

<img width="753" height="367" alt="{BAF83CEE-6CB6-41DF-A541-FE3D2948A062}" src="https://github.com/user-attachments/assets/e7de9e13-d0d2-4f1d-a725-1b1406a4a530" />

**On mgmt01, logout and then re-login as your kerry.allen-adm@kerry.local account.**

* This is used to test if everything went well

<img width="415" height="284" alt="{98B6FF7E-B0D1-4526-AA53-B2DAA3F59D98}" src="https://github.com/user-attachments/assets/6b1d4b3e-77bb-4527-b23c-e835ca60f068" />

### Joining WKS01-kerry to Domain

* Be in WKS01-kerry for it to work obv

<img width="341" height="74" alt="image" src="https://github.com/user-attachments/assets/27d0341c-7eed-4e96-a3ad-9c35166ec35e" />

<img width="233" height="45" alt="image" src="https://github.com/user-attachments/assets/207f5bdd-dfd1-4fad-9234-ed3a0f577f0c" />

<img width="461" height="68" alt="image" src="https://github.com/user-attachments/assets/0009e62e-f36f-47f0-9d64-a9e2ab306d71" />

<img width="779" height="300" alt="image" src="https://github.com/user-attachments/assets/c27b7df2-1f71-45d8-80eb-dc79598b7a60" />

<img width="402" height="458" alt="image" src="https://github.com/user-attachments/assets/cc869da6-81d8-4029-98a4-012597977a7d" />

<img width="405" height="458" alt="image" src="https://github.com/user-attachments/assets/5eb07639-a1ef-425c-8b86-deb382b79b8c" />

<img width="456" height="292" alt="image" src="https://github.com/user-attachments/assets/50edbfa4-9574-4876-acd9-c90f1bed593b" />

SHOULD WORK NOW! 

### Deliverables

`**Deliverable 1:  Invoke powershell on mgmt01 and query the active directory for your three Windows computers:**`

<img width="1125" height="1043" alt="image" src="https://github.com/user-attachments/assets/507b5de5-a710-4019-b4d2-542c2286e470" />

`**Deliverable 2:  Enumerate your two named Domain Users (adjust filter for your name)**`

<img width="1131" height="806" alt="image" src="https://github.com/user-attachments/assets/6ba97917-8d67-4853-baf7-2c25f77ee895" />

`**Deliverable 3:  Print your DNS Server address and DNS A Records.**`

<img width="1301" height="334" alt="image" src="https://github.com/user-attachments/assets/3375f3ad-3113-4f6b-806c-304ca4e0a223" />

<img width="1385" height="360" alt="image" src="https://github.com/user-attachments/assets/47c33dba-2847-45fa-85aa-4d2d22ee245b" />

`**Deliverable 4:  Check the first 3 hops of your route.  Your network route should go through fw01's LAN interface(10.0.5.2) to the WAN default gateway 10.0.17.2 and then out through the CYBER.LOCAL default gateway on the 192.168.4.0/24 Network.  You can use the powershell or the traditional tracert method.  Provide a screenshot.**`

<img width="1217" height="680" alt="image" src="https://github.com/user-attachments/assets/501da8e4-b0ad-4dc2-aa64-f72a1840a125" />

`**Deliverable 5:  Deliverable 3 asked for A records.  Figure out how to enumerate all the PTR records.  Provide the command and the output PTR records.  Here's what the output should look like:**`

<img width="1494" height="280" alt="image" src="https://github.com/user-attachments/assets/81c4a87e-90b4-4fee-ba43-7a39ed5c7767" />

### **New Term 🤔**

**Kerberos Authentication:** 
* Essentially, it's an authentication protocol which is used to verify the identity of a user or a host. According to Fortinet, Kerberos is "a system or router that provides a gateway between users and the internet." So Kerberos acts as a sudo firewall when it comes to preventing cyber threat actors from entering private networks. 

Source: https://www.fortinet.com/resources/cyberglossary/kerberos-authentication

***

### Troubleshooting

<img width="1280" height="720" alt="image" src="https://github.com/user-attachments/assets/f43385f6-ea2c-4cb5-941b-e1899cad65d8" />

* If this ever pops up for you, go into your Server Manager -> Click on **[your name].local** (Domain)

<img width="615" height="226" alt="image" src="https://github.com/user-attachments/assets/e010f845-c475-44fb-acd2-440bbef94772" />

* Then click **Change** 

<img width="515" height="417" alt="image" src="https://github.com/user-attachments/assets/5a0192a9-3abd-475b-80c3-1f65cf6617f1" />

* Rejoin **WORKGROUP** Workgroup
  * This is the default workgroup you're in when you first get the mgmt01-xxxx box. 
* Restart the Computer And Log In to your new xxx.xxx-adm acccount.
  * It should now work!
* Once back, **REJOIN YOUR xxxx.local DOMAIN**
* You will then need to re-add your AD01-xxxx server in order to access DNS and AD DS services. This is you leaving your domain and then rejoining!


