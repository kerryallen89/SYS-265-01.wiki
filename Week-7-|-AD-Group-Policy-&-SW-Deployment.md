# Week 7 - AD Group Policy & SW Deployment

## `Objectives:`

* Setup GPO
* Deploy Application

### Prepare an OU, User & Workstation

Before we get into configuring a Group Policy Object (GPO) within Active Directory (AD), let’s set the AD stage to deploy a software package. Via AD Users & Computers, create a “Test OU”.

<img width="483" height="331" alt="image" src="https://github.com/user-attachments/assets/9fea2cc2-6786-41ff-b2b4-a2c76cb0c2a6" />

This is done by:

* Right-clicking on kerry.local
* Adding a new Organizational Unit

For some fun … use Powershell on AD01 via MGMT01 to figure out how to create another OU called “Software Deploy”, move WKS01 and your regular named account into it, and then delete the Test OU.

## `Deliverable 1. Screenshot showing only your Powershell commands & output on AD01 via MGMT01:` 

* Creating another OU called Software Deploy under your domain.local:

````
New-ADOrganizationalUnit -Name "Software Deploy" -Path "DC=kerry,DC=local"
````
* Moving WKS01 and your regular named account into it:
````
Move-ADObject -Identity "CN=wks01-kerry,CN=Computers,DC=kerry,DC=local" -TargetPath "OU=Software Deploy,DC=kerry,DC=local"

Move-ADObject -Identity "CN=kerry.allen,CN=Users,DC=kerry,DC=local" -TargetPath "OU=Software Deploy,DC=kerry,DC=local"
````
* Deleting the Test OU:
````
Get-ADOrganizationalUnit -Identity "OU=Test OU,DC=kerry,DC=local" | Set-ADObject -ProtectedFromAccidentalDeletion:$false -PassThru | Remove-ADOrganizationalUnit -Confirm:$false
````
**Your GUI Display should look like the screen below once done!**

<img width="489" height="288" alt="image" src="https://github.com/user-attachments/assets/222db830-031b-46a7-9e13-166fe8fd8ec2" />

***

## `Deploying Software via GPO`

One popular GPO feature is deploying software across an AD domain. On MGMT01, download the current Putty x64-bit Windows Installer Package.

Next, create a Share on MGMT01 named ‘Software’ and place Putty’s .msi in it, so users and computers (via GPO) can access & install it shortly.

### Creating OU Share:

<img width="776" height="547" alt="image" src="https://github.com/user-attachments/assets/a3d01428-2031-4768-91c1-4ca19e397b6e" />

<img width="805" height="447" alt="image" src="https://github.com/user-attachments/assets/aa26b24e-d83a-499b-8176-8704bc49df85" />

<img width="809" height="433" alt="image" src="https://github.com/user-attachments/assets/f7299681-d147-4ab5-bdcf-bcb00d5994ad" />

<img width="896" height="357" alt="image" src="https://github.com/user-attachments/assets/022a3323-8000-49e8-a8f2-01ae60d332e4" />

## `Deliverable 2.  Screenshot showing WKS01 under regular named account, doing a quick test of the new Share on MGMT under your regular named account on WKS01 displaying regular account, hostname & share with Putty’s .msi in it, as below:`

<img width="833" height="564" alt="image" src="https://github.com/user-attachments/assets/a323998b-963d-46de-9797-d087612ca626" />

* **Go into file explorer on wks01-kerry and type in `\\mgmt01-kerry.kerry.local\Software` in the search bar**

***

## `Via Group Policy Management Feature on MGMT01`

* You may need to install this, create a new GPO named ‘Deploy SW’ within the Software Deploy OU.

* **Adding the feature since it was not downloaded already**

<img width="783" height="560" alt="image" src="https://github.com/user-attachments/assets/1db51c98-89bf-4eef-8d42-6a822309ffdf" />

**Found in tools → Group Policy Management**

<img width="554" height="370" alt="image" src="https://github.com/user-attachments/assets/807ca0b7-5623-496f-b334-772933b17455" />

**Forest → kerry.local → Click on Software Deploy → Create a GPO on this domain**

<img width="786" height="246" alt="image" src="https://github.com/user-attachments/assets/69f1c4dd-cd5d-43a5-961b-6c2842611245" />

**Edit the new GPO by creating a new Software installation, and assign Putty’s .msi package to deploy.**

* Can be found by clicking edit on the newly created policy

<img width="665" height="225" alt="image" src="https://github.com/user-attachments/assets/cab10984-e5dd-4852-b810-04c2fd5431ef" />

<img width="632" height="236" alt="image" src="https://github.com/user-attachments/assets/95d0ae14-00ff-424b-be31-26d174a67f9b" />

**A completed assigned package should look like below. Then close the GPO Management Editor.**

<img width="785" height="210" alt="image" src="https://github.com/user-attachments/assets/a686f04e-37ef-4b97-b5de-36718a8bd2de" />

**With the new GPO setting, run “gpupdate /force” on WKS01, and then allow the restart when prompted. As always, read the message MS provides to understand why.**

<img width="1111" height="428" alt="image" src="https://github.com/user-attachments/assets/0049ebfd-77ab-4fc2-92ad-447836af2554" />

**Log on WKS01 under your regular named account, and voila ... your new GPO installed Putty.**

<img width="1174" height="410" alt="image" src="https://github.com/user-attachments/assets/279f3258-e136-477c-9bce-1b8f89f4de3f" />

***

## `Deliverable 3: (Part 1) One screenshot of Event Viewer using the GUI displaying the only single System information event log from the source Application Management Group Policy which validates “The install of application PuTTY release 0.80 (64-bit) from policy Deploy SW succeeded” on WKS01.`

**Event Viewer → Windows logs → System → Filter Current Log**

* In This Filter:
  * Event level = Information
  * Event Sources = Application Management Group Policy

<img width="538" height="542" alt="image" src="https://github.com/user-attachments/assets/d5fb53b1-2791-49c5-8814-1875623ab8ab" />

<img width="1062" height="666" alt="image" src="https://github.com/user-attachments/assets/575aa4ec-bbb0-4307-9945-d77f5cb67990" />

## `Deliverable 3: (Part 2) One screenshot of Powershell displaying the only single System information event log from source Application Management Group Policy which validates “The install of application PuTTY release 0.80 (64-bit) from policy Deploy SW succeeded” on WKS01.`

````
Get-EventLog -LogName System -InstanceId 302
````

<img width="1139" height="344" alt="image" src="https://github.com/user-attachments/assets/29f28490-1ffb-4d58-9460-7a373dc78e40" />


