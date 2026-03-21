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

* ado1 > certification authority > kerry-ad01-kerry-ca > properties > certificate #0 > details > copy to file > DER encoded binary > name: ad01-kerry-cert
* new share for certs: File and Storage Services > Shares > start the New Share Wizard > SMB Share - Quick > Enter Name ("Certs")
* move cert from Windows/system32 to \ad01\certs

<img width="841" height="236" alt="{C970B91F-2346-484A-9F92-4E50637E96A1}" src="https://github.com/user-attachments/assets/e5d5c646-21ac-4312-93fd-280891e6ae5d" />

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

<img width="744" height="477" alt="{515A07AE-E72D-4C4D-ADED-12060D23BDB1}" src="https://github.com/user-attachments/assets/73a02c89-e032-4ae0-8d66-aac284bb4629" />

<img width="744" height="417" alt="{046D842D-44D8-4476-8D46-0787DC5037A7}" src="https://github.com/user-attachments/assets/a78a3401-bc10-40cd-ab86-1d68533d5126" />

* view that this certificate was issued by ad01 by viewing it under kerry-ad01-kerry-ca issued certs

## `Deliverable 2. Screenshot of Sub-CA’s certificate.`

<img width="752" height="532" alt="{72F2211D-661B-4EE2-A9E9-1AE16D63501B}" src="https://github.com/user-attachments/assets/0bc92a22-87e0-4931-aba8-bea261e2bdbd" />

***

## `Configuring Certs`

On the Sub-CA, you are going to create a custom cert from a cert template to set it up for auto enrollment. Opening its CA console, right-click Cert Templates to manage them. Yes … There are plenty of Cert Templates to choose from.

Instead of modifying an existing Cert Temp, you are going to duplicate one. Duplicating the User Template, name the new template “Champ Lab User”, and edit to add the extension for Smart Card Logon. Since we do not have email in our infra, remove email references from “Champ Lab User”’s Subject Name. Before closing the Cert Template Console, modify the template’s Security to allow Authenticated Users Read + Enroll + Autoenroll permissions.

### Creating a Custom Cert from a Cert Template

* Navigate to kerry-mgmt01-kerry-ca (sub ca) > Certificate Templates > Manage > "User" Template > Duplicate Template
  * General tab > Name: Champ Lab User
  * Extensions tab > Edit > Add > Smart Card Logon

<img width="939" height="719" alt="{B5DFA15F-605A-4678-B5A8-25A52AEF37BA}" src="https://github.com/user-attachments/assets/0bbbe96c-e67d-4096-b8d3-c97bfed083fd" />

* Subject Name tab > Remove "Include email name in subject name" and uncheck "email name"

* Security tab > Authenticated users can read, enroll, and autoenroll

* back to kerry-mgmt01-kerry-ca > Certificate Templates > New > Certificate Template to Issue > Champ Lab User

