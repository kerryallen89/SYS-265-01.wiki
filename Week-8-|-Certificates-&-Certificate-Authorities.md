# Week 8 - Certificates & Certificate Authorities

### Objectives:
* Create Root + Sub CAs
* Create custom cert templates
* Deploy custom cert templates for auto enrollment via GPO

### Prepare

Certificate Authorities (CA) are paramount in creating the “web of trust” we use daily. In this exercise as reviewed in class, you will create 2 CAs and deploy a custom certificate template for user auto enrollment via GPO.

Additionally, as we discussed in class in this and previous exercises, this exercise provides ~ 80% which requires you to provide the remaining portion. The referenced “Reliable Resources” are rather solid sources which provide in-depth technical detail. Industry relies heavily on in-depth technical resources like this, so I’m introducing this method of learning as yet another way of augmenting your technical learning.

***

## `Installing a CA`

Add AD CS role on ad01, selecting its role as a CA. Once installation is finished, select to Configure AD CS. 

Since we’re making an Enterprise CA, best make certain -adm account is in the Enterprise Admins group before proceeding. Select CA role. Select Enterprise CA setup type. Select Root CA, since it is the first CA. Create a new private key; SHA512 at 4096-bit key length is fairly strong. Specify a Common Name which identifies you. Specify 7 years for the validity period (lucky number and all). 

* ad01 needs root CA role
* mgmt01 > server manager > all servers > ad01 > add roles and features > server roles > AD CS role (first one) > role is CA

<img width="786" height="354" alt="{D8A6C7C7-1A79-4A51-BF00-489F93992A3E}" src="https://github.com/user-attachments/assets/69517ed9-1ac7-45f7-b1b8-d61c1b3ff44a" />

<img width="782" height="331" alt="{3BEF4C49-9FCA-43E8-A077-2759F1F35CDE}" src="https://github.com/user-attachments/assets/bee1f038-b85c-4b91-97b6-4d0135d79131" />

<img width="784" height="557" alt="{5CA3CAFC-D59D-4718-AC4A-2A05EE126C93}" src="https://github.com/user-attachments/assets/b1cc52f8-6a28-4af2-a4b2-1a2f2eaff1dd" />

* make sure named admin account is an Enterprise Admin
* Active Directory Users and Computers > Enterprise Admins > Properties > Members > Add > kerry.allen-adm
* Configure Active Directory Certificate Services on the destination server > authenticate as administrative user > configure Certification Authority role > setup as Enterprise CA > Specify Root CA > Create New Private Key > SHA512 4096 bits > can leave CA name as is > Validity Period 7 years

<img width="759" height="556" alt="{1E1D4B0C-3D90-46FE-8ED4-E7DCE8BBD348}" src="https://github.com/user-attachments/assets/8279858e-cd12-4680-a976-75c318ff4410" />

<img width="751" height="294" alt="{31B029EB-7ACF-478E-92AA-90003ED78D58}" src="https://github.com/user-attachments/assets/32368f45-671d-4101-95e7-8651b51780f1" />

<img width="753" height="403" alt="{5AACCEAE-F267-4BF4-A738-DA33668AD17F}" src="https://github.com/user-attachments/assets/7ccbab98-c0d0-4f8a-a0fd-5b5f65d4cc18" />

<img width="759" height="398" alt="{A1E7C641-758E-4629-BA5C-1F416D4976F8}" src="https://github.com/user-attachments/assets/ab45ca26-cf38-4ae4-a1da-a69b00cd3d3f" />

<img width="763" height="372" alt="{C125FD4B-1D24-4617-9BB6-41DA05274A31}" src="https://github.com/user-attachments/assets/bc642ad9-8e98-4ede-8059-2864ffd01fd6" />

<img width="755" height="425" alt="{5E6BE265-18D3-4471-902B-5A3AEBBCE41A}" src="https://github.com/user-attachments/assets/c1bac9b8-c8e8-4548-92b2-415439b1b95d" />

* mgmt01 needs ad cs tools feature
* server manager > all servers > mgmt01 > add roles and features > features > remote server admin tool > role admin tools > active directory certificate services tools

<img width="783" height="476" alt="{BEDFBCBC-A381-40EC-A6A2-818DFB712240}" src="https://github.com/user-attachments/assets/12fe4b71-7121-41dc-b769-dde395a8d0b5" />

<img width="782" height="368" alt="{F0079331-7D6D-440F-A1FD-EE4E7CA424DE}" src="https://github.com/user-attachments/assets/77e90cb9-de4f-4b4c-b192-78d0f1a548f1" />

<img width="782" height="560" alt="{36EA2AF2-DA61-4FCE-A34B-85C0B54AFE46}" src="https://github.com/user-attachments/assets/d675aa91-53a5-414a-9701-865ef425408d" />

## `Deliverable 1. Screenshot of Root CA’s certificate.`

<img width="983" height="534" alt="{07C13A3F-BF79-4DF0-B304-FD81CA9E5BE5}" src="https://github.com/user-attachments/assets/7f5a1f19-e49c-4c94-8d3e-509e5b373d78" />

* ad01 > certification authority > kerry-ad01-kerry-ca > properties > certificate #0 > details > copy to file > DER encoded binary > name: ad01-kerry-cert
* new share for certs: File and Storage Services > Shares > start the New Share Wizard > SMB Share - Quick > Enter Name ("Certs")
* move cert from Windows/system32 to \mgmt01\Certs

<img width="848" height="192" alt="{69DFD602-38E9-4DE8-AF11-A51F39E025B4}" src="https://github.com/user-attachments/assets/2f0ba2de-e3a1-44c4-b248-1b71b7073fe7" />

*** 

## `Installing a Subordinate CA`

On mgmt01, you are going to create a Subordinate CA (Sub-CA), which is lower in hierarchy than the Root CA. You’ll use the Sub-CA to actually issue certs; Root CAs are used to create Sub-CAs. The process starts off similarly by adding the AD CS role, selecting the CA & CA Web Enrollment services, and leaving the IIS role configs as default. Once the installation is complete, continue to Configure AD CS.

This should also look familiar using the -adm account, selecting both the CA and CA Web Enrollment Role Services. Select Enterprise CA setup type, and here select Subordinate CA since it is not the first CA. Create a new private key w/ same crypto specs. There’s a new Cert Request window, since this is a Sub-CA, it is going to create a Cert Request to the Root CA which is the Sub-CA’s parent CA (here’s that “Web of Trust” being built).

### Instructions

* mgmt01 > server manager > all servers > mgmt01 > add roles and features > server roles > AD CS role (first one) > roles are CA and CA Enrollment Web Service > leave IIS config as is

<img width="782" height="322" alt="{6F337D79-1151-415C-BCA7-DCD610B31392}" src="https://github.com/user-attachments/assets/b57e5efd-7fa4-40d8-902a-334806da2ec6" />

<img width="788" height="563" alt="{1F4C8B1F-9761-4E6D-99C2-F67E1F201FE9}" src="https://github.com/user-attachments/assets/d0d8511c-909d-47ed-82da-a1c90aa674c7" />

<img width="775" height="556" alt="{FFC1D705-81E5-4E0D-B4A9-A0C5A4160777}" src="https://github.com/user-attachments/assets/281836e3-70e8-4655-a166-c1b292617741" />

* Configure Active Directory Certificate Services on the destination server > CA and CA Enrollment Web Service (do one and then the other if there's an error) > Enterprise CA > Sub CA > Create New Key > SHA512 4096 bits > leave name as is > request cert from parent CA (ad01)

<img width="764" height="517" alt="{6D817397-BD4A-43B4-9A05-4D6429FA60D2}" src="https://github.com/user-attachments/assets/9e430bef-79b6-4d8b-8433-29adaee6dfda" />

<img width="758" height="452" alt="{A55F0639-350B-4E33-B7FF-39F111070810}" src="https://github.com/user-attachments/assets/c2aa1b5c-5229-44cb-9bb6-a144aac94721" />

### Certificate Enrollment in Web Services Setup

* CA Name (Target is MGMT01-xxxx) -> Windows Integrated Authentication -> Use Built-In Application Pool Identity -> Existing SSL Encryption (MGMT01-xxxx cert)

<img width="759" height="446" alt="{078437BC-71E6-4852-8426-06DA3C29FF1B}" src="https://github.com/user-attachments/assets/bb3e33c3-e812-43f4-938b-3c168b34ff5a" />

<img width="760" height="397" alt="{8F1CFABB-AE7A-4F4A-8D0C-62EC704ED7C9}" src="https://github.com/user-attachments/assets/92b50a21-a1e3-4566-8784-7a1e704fb163" />

* view that this certificate was issued by ad01 by viewing it under kerry-ad01-kerry-ca issued certs

## `Deliverable 2. Screenshot of Sub-CA’s certificate.`

<img width="748" height="550" alt="{CC911C7A-29FD-44E9-AD7F-07F23B900686}" src="https://github.com/user-attachments/assets/576d95a4-e640-4a25-a231-cf7f7031740c" />

***

## `Configuring Certs`

On the Sub-CA, you are going to create a custom cert from a cert template to set it up for auto enrollment. Opening its CA console, right-click Cert Templates to manage them. Yes … There are plenty of Cert Templates to choose from.

Instead of modifying an existing Cert Temp, you are going to duplicate one. Duplicating the User Template, name the new template “Champ Lab User”, and edit to add the extension for Smart Card Logon. Since we do not have email in our infra, remove email references from “Champ Lab User”’s Subject Name. Before closing the Cert Template Console, modify the template’s Security to allow Authenticated Users Read + Enroll + Autoenroll permissions.

### Creating a Custom Cert from a Cert Template

* Navigate to kerry-mgmt01-kerry-ca (sub ca) > Certificate Templates > Manage > "User" Template > Duplicate Template
  * General tab > Name: Champ Lab User
  * Extensions tab > Edit > Add > Smart Card Logon

<img width="941" height="705" alt="{E7B94388-9E69-42B1-8C71-0BA319AF093F}" src="https://github.com/user-attachments/assets/8a015b07-a3d8-4e8d-b043-81b52e30e9bf" />

* Subject Name tab > Remove "Include email name in subject name" and uncheck "email name"

* Security tab > Authenticated users can read, enroll, and autoenroll

* back to kerry-mgmt01-kerry-ca > Certificate Templates > New > Certificate Template to Issue > Champ Lab User

<img width="619" height="392" alt="{370A9328-2E92-4C22-AF69-8921C514102B}" src="https://github.com/user-attachments/assets/32720022-86a4-405b-8d90-153d0f4b1b5d" />

## `Group Policy for Auto Enrollment`

The most effective way for auto enrollment is using our good friend, Group Policy. Create a new Group Policy named “Champ Lab Users” at the Domain level (affecting everyone and everything w/in the Domain). Navigate to user > policies > windows settings > security settings > public key policies to enable client auto enrollment and selecting every setting.

* **Search & Open Group Policy Management Console > Forest: kerry.local > Domains > kerry.local > Create a GPO in this domain, and Link it Here > Name: Champ Lab Users**

* **Click Champ Lab Users > Edit > User Configuration > Policies > Windows Settings > Security Settings > Public Key Policies > Certificate Services Client - Auto Enrollment > Select Enabled and All Boxes as shown below:**

<img width="1095" height="624" alt="{3A7BE32E-99A7-4B2F-A4AB-AD909637F68F}" src="https://github.com/user-attachments/assets/4569a1bf-4766-4164-9ecc-7cd397c2f2e9" />

* And now, the moment of truth … logon wks01 and running Powershell as Admin, trigger AD GPO updates via “gpupdate /force”.

* First, display the results of the active group policies on wks to confirm the new GPO is applied.

***

## `Deliverable 3. Screenshot of successfully applied GPO via gpresult /r.`

<img width="730" height="756" alt="{B48F47BF-4552-4E14-AFF2-4D4EA2A5D555}" src="https://github.com/user-attachments/assets/df4834a1-7ae3-4add-8700-4b9e5b960f19" />

<img width="587" height="602" alt="{168ACCA6-5738-41BE-9B98-4C170F441814}" src="https://github.com/user-attachments/assets/66fc8719-9185-4403-928a-f46f1ade7e3c" />

### Find the newly auto-enrolled cert by adding the Certificate Snap-in via Microsoft Management Console
* Search "Run"
* Enter "mmc"
* File > Add/Remove Snap-ins
* Choose Certificate Store > Current user
* Expand the Certificates tree to view kerry-ad01-kerry-ca

## `Deliverable 4. Screenshot of successfully applied custom cert template including Smart Card Logon issued to a domain user account via GPO.`

<img width="1089" height="294" alt="{1C22043A-169A-47AB-AD83-BF26525A8973}" src="https://github.com/user-attachments/assets/7b477c63-0289-4705-abd3-9b117ac08741" />

***

## `Installing Windows Admin Center`

While we might love our Server Management Console, there’s another alternative tool allowing host management, although this one relies upon web services allowing for greater flexibility.

* visit: https://microsoft.com/en-us/evalcenter/download-windows-admin-center
* Express Setup, Generate a self signed cert, Disable automatic updates, Install
* visit: https://localhost/
   * login: KERRY\kerry.allen-adm, password
* Add > Servers > ad01-kerry
* Add > Windows PCs > wks01-kerry

### `Deliverable 5. Screenshot of the 3 Windows domain hosts.`

<img width="896" height="325" alt="{23992029-6525-4887-9518-0C358A83549D}" src="https://github.com/user-attachments/assets/9ff223c3-0544-4ee2-92c6-92a22570e290" />

### Extensions
* Settings > Extensions > Active Directory > right click > Install
* Settings > Extensions > DNS > right click > Install
* Settings > Extensions > Installed Extensions > All Azure Extensions > right click > Uninstall
* Settings > Extensions Installed Extensions > All Cluster Extensions > right click > Uninstall

<img width="899" height="302" alt="{464FA317-FD80-4866-98EC-DBA02B46E54D}" src="https://github.com/user-attachments/assets/a60de01b-17c5-4390-b347-adcf6fac6b81" />

