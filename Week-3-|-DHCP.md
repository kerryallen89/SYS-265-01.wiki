# Week 3 - DHCP

### Installing DHCP tools to Windows AD Core

**Go to Server Manager on Mgmt01-kerry**

<img width="812" height="301" alt="image" src="https://github.com/user-attachments/assets/24b6955a-01de-4c7a-8b0c-4c8c3f55f635" />

**In Server Roles, add `DHCP Server`**

<img width="744" height="357" alt="image" src="https://github.com/user-attachments/assets/4f0d0f50-7f24-42aa-bed0-1d712ef5c9de" />

<img width="753" height="269" alt="image" src="https://github.com/user-attachments/assets/653c2b30-4dc7-4a5b-a689-3256c8aba30f" />

**MAKE SURE IT'S YOUR ADMIN ACCOUNT (IE: KERRY\kerry.allen-adm)**

<img width="643" height="501" alt="image" src="https://github.com/user-attachments/assets/e62c88ef-4ba2-4f35-a45d-9491ef9e24a1" />

### Configuring DHCP Server + New Scope

<img width="697" height="189" alt="image" src="https://github.com/user-attachments/assets/1dc5cb9a-1e8b-415e-aef4-1a245065432e" />

<img width="310" height="218" alt="image" src="https://github.com/user-attachments/assets/fc675d0f-4b43-47e8-a59d-26065f295e15" />

<img width="542" height="426" alt="image" src="https://github.com/user-attachments/assets/693ad95f-dbc2-4ddd-bae5-cbdbd5b56cb7" />

* Start IP Address: 10.0.5.150
* End IP Address: 10.0.5.175
* Length: 24
* Subnet Mask: 255.255.255.0

<img width="514" height="427" alt="image" src="https://github.com/user-attachments/assets/e57cc2c2-4797-4b89-9cbb-dd92ef705c0e" />

Note: Leave the **Add Exclusions and Delay** Page blank. If we had devices that need __specific__ IPs to function, they would go here.

<img width="511" height="336" alt="image" src="https://github.com/user-attachments/assets/c66a52dd-5d64-41ee-8ee0-bfbcc0fabd61" />

We can leave the **Lease Duration** the same, no need for a change 💯 

<img width="512" height="273" alt="image" src="https://github.com/user-attachments/assets/83b1428b-0432-4395-a8cc-4438fab979c5" />

On page labeled **Router (Default Gateway)** add the IP Address:
* 10.0.5.2
* Then click **Add**

<img width="516" height="310" alt="image" src="https://github.com/user-attachments/assets/8407962a-d4ed-4ff7-8a8f-f3cdfc47d44e" />

After this step, just complete the Wizard with all the default options it throws up :)

### Configuring Wks01-kerry

**Steps to take beforehand:**
* Go to Ethernet IPv4 Settings
* Configure it to `Automatic` instead of `Manual`

<img width="397" height="453" alt="image" src="https://github.com/user-attachments/assets/8dfd4c7b-d2a7-48d0-8fc5-e294cf4258a1" />

Open Command Prompt and Run:
* ipconfig /release
* ipconfig /renew
* ipconfig /all

<img width="501" height="391" alt="image" src="https://github.com/user-attachments/assets/3f83b928-8d41-4ca1-892d-85c988347451" />

<img width="725" height="500" alt="image" src="https://github.com/user-attachments/assets/68db7ac2-f5c1-4011-88ca-9dc7be21027e" />

### Creating a PowerShell Script that locates the following info:
* Named Domain User: kerry.allen-adm
* IPv4 Address: 10.0.5.150
* DHCP Server IP: 10.0.5.5
* Gateway IP: 10.0.5.2
* DNS IP: 10.0.5.5

**The PowerShell Script Used:**

````
# Used to locate the Domain User and then assign it to a variable
$DomainUser = [System.Security.Principal.WindowsIdentity]::GetCurrent().name

# Get the IPv4 address of the current computer (ie. Wks01-kerry)
$IPv4Address = Get-NetIPAddress | Where-Object { $_.AddressFamily -eq "IPv4" -and $_.PrefixLength -eq 24 }

# Get the DHCP Server IP
$DHCPServerIP = Get-WmiObject -Class Win32_NetworkAdapterConfiguration | Where-Object { $_.DHCPEnabled -eq $true } | Select-Object -ExpandProperty DHCPServer

# Get the Gateway IP
$GatewayIP = (Get-NetIPConfiguration | Where-Object { $_.IPv4DefaultGateway } | ForEach-Object { $_.IPv4DefaultGateway | Select-Object -ExpandProperty NextHop })

# Get DNS Server Address
$DNSServer = Get-DnsClientServerAddress | Select-Object -ExpandProperty ServerAddresses

# Output the Network Information
Write-Host "Named Domain User: $DomainUser"
Write-Host "IPv4 Address: $($IPv4Address.IPAddress)"
Write-Host "DHCP Server IP: $DHCPServerIP"
Write-Host "Gateway IP: $GatewayIP"
Write-Host "DNS IP: $DNSServer"
````

### Deliverables:

***

**Deliverable 1: Log into wks01 as your named domain admin and configure the Network Adapter such that the IP address and DNS server are retrieved automatically from your new DHCP server.**

<img width="720" height="568" alt="image" src="https://github.com/user-attachments/assets/1859cfb9-bc6b-46a0-a363-7ece7ce9294c" />

**Deliverable 2: Create a focused Powershell script “dhcp_check.ps1” (with relevant comments) which provides at least the relevant data elements below:**

* Named Domain User
* IPv4 Address 
* DHCP Server's IP
* Gateway's IP
* DNS' IP

<img width="1236" height="618" alt="image" src="https://github.com/user-attachments/assets/99b84729-da3a-4dfc-8b34-94b33bc265c9" />
