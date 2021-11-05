---
tags: 📝️/🌱️
aliases: 
  - 
cssclass: 
---

#### [[F21 Windows Server Lab]]

---
### Lab Exam 1 Labs
- [[Laboratoire 02 - D‚l‚gu‚s dans AD2020.pdf]]
- [[Laboratoire 03 - Ma premiŠre GPO.pdf]]
- [[020 School/Fall 2021/F21 serveur windows/--uploads/Lab 4 PowerShell.pdf]]
- [[020 School/Fall 2021/F21 serveur windows/--uploads/Lab5 Labo_01_-_Automatisation_AD.pdf]]
- [[020 School/Fall 2021/F21 serveur windows/--uploads/Lab 6 Labo_Core_Server_1.pdf]]
- [[020 School/Fall 2021/F21 serveur windows/--uploads/Lab 7 Labo_Permissions.pdf]]
- [[020 School/Fall 2021/F21 serveur windows/--uploads/Lab 8 Labo_Routing_and_Remote_Access.pdf]]
- [[020 School/Fall 2021/F21 serveur windows/--uploads/Lab 9 Labo_DFS.pdf]]
- [[020 School/Fall 2021/F21 serveur windows/--uploads/Lab 10 Laboratoire_10_DHCP_avance.pdf]]
- 
### [[What is a subnet mask]]

# [[2021-09-13 Lab 1]]
## Documentation lab 1
[[Laboratoire 01 - Mise en place du r‚seau virtuel.pdf]]

-Installer ISO Windows server 2019 

-Installer VM avec ISO Windows server 2019 

-Retirer CTRL-ALT-DEL dans local security policy
[[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211001132836.png]]

- Install VMWare Tools

- Passwords: 
	- windows 10 : 
		- username : admin
		- passw: Password1
	- Server 2019
		- user: Administrator
		- pass: Password1

### Notes lab 1
- IP addresses to use:
	- 192.168.15.0/24
	- (use something else than 192.168.15.0)



### Setting up the network on VM Server 2019
- regarder les paremetres de la carte reseau:
	- ipconfig /all
	- from home:
		- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211003185532.png]]
- *Control Pannel*
	- `Control Panel\Network and Internet\Network and Sharing Center`
	- *Change Adapter Settings*
	- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211001123552.png]]
	- Right-click Ethernet 0, *properties*, *IPv4*, properties button, *Use the following IP address:*
	- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211001123701.png]]
#### Settings for static IP
- IPv4 : Static address settings
	- IP : 192.168.14.21
		- or: 192.168.15.200 (254 usable hosts  for /24 or 255.255.255.0---large number for servers)
		- or 192.168.0.254 (home)
	- subnet mask: 255.255.255.0
	- default gateway: 192.168.14.1 (router or default gateway is always .1)
		- or 192.168.15.1
		- or 192.168.0.1 (home)
- DNS: 
	- preferred: 192.168.14.21 (same as IP)
		- or : 192.168.15.200
		- or 192.168.0.254 (home)
	- alternate: 127.0.0.1
	![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211001131028.png]]
- Click "OK", and "CLOSE" it!! (if you don't close, ipconfig will not show latest change)

- Verifier: avec `ipconfig` ou `ipconfig /all`
	- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211001131227.png]]
	-  ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211001131300.png]]



### Setting up the network on VM Windows 10
#### Setting up DHCP on Windows 10
- *Control Panel*
	- Control Panel\Network and Internet\Network and Sharing Center
	- *Change Adapter Settings*
	-  Right-click Ethernet 0, *properties*, *IPv4*, properties button
		-  ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211001132034.png]]
		-  IPv4, *Properties*
			-  Obtain address automatically : DHCP
			-  ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211001132244.png]]
			-  ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211001132316.png]]
#### Verify with `ipconfig`
-  ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211001132538.png]]

### Ping VM Server 2019 
#### Retirer le firewall pour ping
- `Control Panel\System and Security\Windows Defender Firewall`
- **Turn Windows Defender Firewall ON or OFF** on VM Server 2019
	- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211001133243.png]]
- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211001133316.png]]
- **Turn Windows Defender Firewall ON or OFF** on VM Windows 10
- ping VM Server 2019 machine
	- `ping  192.168.14.1`

#### On VM windows 10, ping VM Server 2019 
- On VM windows 10, ping the VM 2019 Server that has home ip: 192.168.0.254
- `ping 192.168.0.254`
- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211003191346.png]]
- if you get * request timed out* message
	- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211003191420.png]]
	- make sure to turn off firewall on VM Server 2019


### Putting a LAN segment
**VM Windows 10 **
- 1. Add a LAN Segment
	-  VMware-->VM-->Settings
	- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211004110701.png]]
- 2. Add a static IP
	- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211004111010.png]]
	- Example.: 
		- IP address: 192.168.14.200
			- or IP (home): 192.168.0.200
		- Subnet mask: 255.255.255.0
		- Default Gateway: 192.168.14.1
			- or home DG: 192.168.0.1
		- Preferred DNS server: 192.168.14.21 (same as VM server 2019)
			- or DNS (home): 192.168.0.254  (same as VM server 2019)
		- Alternate DNS server: blank
- 3. Remove Firewall
	- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211004111034.png]]

**VM Server 2019 **
- 1. Add a LAN Segment
	-  VMware-->VM-->Settings
	- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211004110701.png]]
- 2. Add a static IP
	- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211004111202.png]]
	-
	-  **Ex.: USE A DIFFERENT IP than WINDOWS 10 (USE SAME default gateway AND SAME DNS)**
		- IP address: 192.168.14.21
			- or IP (home): 192.168.0.254 
		- Subnet mask: 255.255.255.0
		- Default Gateway: 192.168.14.1 (SAME)
			- or home DG: 192.168.0.1 (SAME)
		- Preferred DNS server: 192.168.14.21 (SAME)
			- or DNS (home): 192.168.0.254 
		- Alternate DNS server: 127.0.0.1 (NOT BLANK)
		- or AD DS 10.0.0.200 (recorded demo)
			- 
- 3. Remove Firewall
- 
### Info Server Management Setup
- On VM Server 2019, 
#### Change Computer Name/ Name Server : DC1
- click on *Computer name*
	- in *System Properties*, click on *Change...*	
		- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211003195055.png]]
		- Type the desired *Computer name:* :  ex DC1 (lab) ou Server2019(Mel onenote)
			- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211004005237.png]]
		- click **OK** to confirm that you will RESTART the computer to implement the name change
		- In the **System Proprerties** window, click the CLOSE button
		- In the Microsoft Windows dialog box, click Restart NOW

##### Differences between workgroup and domains
- [[020 School/Fall 2021/F21 serveur windows/F21 Windows Serveur Notes#Difference between Workgroups and domain]]
#### Joining the server to a domain
- Before joining the server to a domain, evaluate the role of your server.
	- if you server is going to be a **Domain Controller (DC)**, then there is no need for it to join a domain, as **adding the AD DS role** will automatically make your server a domain controller.
		- a DC is responsible for granting access to domains. It is a server that is responible for securely authenticating users to access resources in an organization's network.
			- numbers are used to identify priorities: DC1, DC2 etc.
		- **A domain is a logical groupings of users, computers, peripheral devices, and network services.
			- from the perspective of network architecture, usually, domains are centralized network environments where **authentication is governed by a DC**
			- In Windows Server, the domain is powered by the AD DS role. 
	- if your server is going to have a role other than AD DS, then as a domain member, it must join the domain using the following steps:
		- 1. In the **properties** section, click the highlighted workgroup
		- 2. In the **System Properties** window, click the **change** butto.
		- 3. In the** Computer Name/Domain Changes window**, select the **Domain**: option and click the textboxt to provide your organization's domain, then click OK
		- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211004005854.png]]
		- 4. In the Windows Security window, enter the name and password of an account with a permission to join the domain, and then click OK.
		- 5. The Computer Name/Domain Changes dialog box welcomes your server to your organization's domain. Click OK to close it.
		- 6. Click OK to confirm that you will restart your server to apply these changes.
		- 7. In the System Properties window, click the Close button.
		- 8. In the Microsoft Windows dialog box, click Restart Now.

#### Enabling Remote Desktop
dauti_2019 p.121

#### Setting up the IP address
dauti_2019 p.122

#### Turning off IE enhanced security
p.124

#### Changing time zone
dauti 2019, p.125
To change the time zone, as in Figure 4.34, take the following steps:
- In the **Properties** section, click the highlighted time zone setting.
- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211004013156.png]]
- In the **Date and Time** window, click the **Change time zone... **button.
- In the **Time Zone Settings** window, click the drop-down list to select your time zone **UTC-05:00 Eastern Time (US Canada)** or **EST ou -5 UTC**.
- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211004013514.png]]
- Click **OK** to close the Time Zone Settings window.
- Again, click **OK** to close the Date and Time window:
- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211004011140.png]]

### Configure Server 2019
-  Active Directory(AD) and Domain Name System (DNS) roles in Server 2019
-  Installing AD DS and DSN roles
#### Installing AD DS and promoting the server to Domain Controller (DC)
- 
To install the AD DS role in Windows Server 2019, complete the following steps:
- 1. Click the Start button, and then, in the Start menu, click the Server Manager tile.
- 2. In the Server Manager window, in the WELCOME TO SERVER MANAGER
section, click Add roles and features
![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211004013656.png]]
![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211004013004.png]]
- 3. With the Add Roles and Features Wizard open, click Next.
- 4. Select the **Role-based or feature-based installation**option and click Next.
- 5. With the **Select a server from the server pool** option checked, click Next.
- 6. Select the **Active Directory Domain Services** role, as shown below and then click Next: **Note: DNS Server and DHCP Server (only when required for DHCP) can also be added**   **DFS can also be added --see intra for more info**
![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211004013927.png]]
![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211004115206.png]]

- 7. Click the **Add Features** button when the **Add features that are required for Active Directory Domain Services?** window is displayed. Click Next.
- 8. Accept the default settings in the **Select feature**s step and click Next.
- 9. Take your time to read the AD DS description and the things to note regarding
AD DS installation. Then, click **Next**.
![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211004014607.png]]
- 10. Confirm the installation selections for the AD DS role and click the **Install**
button.
![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211004110344.png]]
- 11. Either hit Close or wait until the installation progress reaches its end.
- 12. Click Close to close the Add Roles and Features Wizard.
- 13. In **Notifications**, click **Promote this server to a domain controller**.
![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211004114800.png]]
- 14. In the AD DS configuration wizard, select the **Add a new forest option**, as shown, and then enter **Root domain name**. Click Next  
![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211004014211.png]]
	- Root domain name: **gabroy.local**
![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211004121032.png]]

- 15.   Accept the defaults for the forest and domain functional levels, and enter the Directory Services Restore Mode (DSRM) password. Click Next.
		- Password : **Password1**
![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211004121522.png]]
Click next till the end
- 16. (If you have an existing DNS on your network, manually create a delegation for
that DNS server to enable reliable name resolution from outside of your domain.
Otherwise, no action is required.) Click **Next**.
- 17. (Either accept the default NetBIOS entry or change it accordingly.) Click **Next**.
- 18. Either accept the default paths or change them accordingly. Click **Next**.
- 19. Review your options and click **Next**.
- 20. Since the prerequisites are met, click **Install**.
- 21. The server will restart to complete promoting itself to a DC
- 22. Notice the change in username when at login
![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211004122305.png]]

#### Installing the DNS role (and DHCP role)
Similar to the AD DS role, the DNS in Windows 2019 is a role that is installed using Server Manager
Note that when installing DNS role, it can be installed either as a separate role or alongside AD DS (see above step 6 [[020 School/Fall 2021/F21 serveur windows/F21 Windows Server Lab#Installing AD DS and promoting the server to Domaine Controller DC]] )
![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211004115533.png]]
- ADD FIle sharing services---3 to add @note
### Understanding OUs and containers
p.175
- The AD users and computers console provides OU and default containers.
- [[020 School/Fall 2021/F21 serveur windows/F21 Windows Serveur Notes#What are OUs p 175]]
#### Create a copy of the Administrator account and name it Chef
![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211004122223.png]]
- In Server Manager, click on the **Tools** (top right), and Open **Active Directory Users and Computers**
- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211004122034.png]]
- In Active Directory Users and Computers, click on **gabroy.local,** and **Users**
- Right click on **Admnistrators** and cllick on **Copy...**
	- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211004213719.png]]
	- First name: Chef
	- User logon name: **chef**@gabroy.local
	- User logon name: `GABROY\chef`
	- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211004214036.png]]
	- At the next Screen, enter the password `Password1` and Check **Password never expires**
		- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211004214303.png]]
		- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211004214325.png]]
		- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211004214404.png]]
	
	

#### Create User Client1 in gabroy.local
Similar steps as above for Chef
- In the Users folder:
	- Click on icon (top right) that says *Create new user in the current container*
	- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211004214707.png]]
	- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211004214839.png]]
	- Set password to `Password1` and select *Password never expires*
		- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211004214949.png]]
		- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211004215018.png]]
		- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211004215133.png]]

###### Add member of..for Client1
-Double- Click on Client1, in *Client1 Properties* window, Click on the *Member of* Tab, Click on **Add...**
![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211004232031.png]]
- In the *Select Groups* window, click on **Object Types...**, and select *Built-in security principals* and *Groups*
- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211004232139.png]]
- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211004232356.png]]
- In the *Select Groups* window, click on **Advanced...**,
- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211004232422.png]]
	- In *Select Groups* window, click on **Find Now**
	- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211004232550.png]]
	- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211004232620.png]]
	-**Administrators: local Admini**
	- **Domain admi: highest rights, domain admin**
### Connect Windows 10 to Windows Server 2019 (Connect Client1 to Domain) VCV
- In Windows 10, search for *About this PC*
- Click on *Rename this PC(advanced)* and in the *System Properties* window, click on **Change...**
- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211004233221.png]]
	- Enter the following:
		- Computer Name: Client1
		- Member of...Domain: gabroy.local
		- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211004234017.png]]
		- click OK
	- *Windows Security* window, Enter the name and password of an account with permission to join the domain
		-name: gabroy\client1
		- password: Password1
		- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211004234158.png]]
	- You have a new pop-up *Computer Name/Domain Changes*
		- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211004234242.png]]
	- Restart computer to apply changes
	- Going back to VM Server 2019, in the *Active Directory Users and Computers*, click on *Computers*, Client1 now appears as Computer
	- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211004234637.png]]

### Adding OU (VM Server 2019) Create Objects
- Sur Server2019, create units
- *Tools-->Active directory Users and Computers*
- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211005014746.png]]
- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211005014809.png]]
-  Click, gabroy.local, Right Click and Select *New*, then click **Organizational Unit**
	-  create HR, Comptabilite, Excec, ...Groupes
- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211005145148.png]]
### Adding Groups
![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211005014839.png]]

### Group Policy (VM Server 2019)
- Using Server Manager, and Group Policy Management
![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211005014444.png]]
### Download Windows Admin Center on Windows 10
- 1. Visit https://aka.ms/WACDownload
- Once the download completes, install it like you would any other software. 
- Pay close attention to the screen asking you to select a port – if you change that port, you will need to remember it. 
	- By default, it is set to 6516 .
- Also, pay close attention to the message you receive after the install is finished!
![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211005005227.png]]
- 2. Once the Windows Admin Center has installed, click on the Start menu and find
Windows Admin Center. It should launch https://localhost:6516/ in your
web browser. Feel free to browse the tour.
- 3. Once the Windows Admin Center has loaded, under All connections, click Add
and choose Servers:
![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211005005516.png]]
![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211005005545.png]]
- 4. Click the menu for Search Active Directory and search for `*`. This will show you
every server in your domain. Put a checkmark next to the servers you wish to
manage and click Add:
![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211005005705.png]]
![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211005010139.png]]
![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211005010154.png]]

#### Faire un Ping sur Windows 10 (LAN Segment required)
- ping DC1.gabroy.local
- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211005010711.png]]
- onenote example
	- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211005010749.png]]


#### Add DC1 to Windows Admin Center
- Click on **+Add**, **Add** Servers, Enter Server name: **DC1**
- Select Use another account for this connection
	- Option1:
		- Username: `gabroy\chef`
		- Password: Password1
		- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211005012117.png]]
	- Option 2:
		- Username: `gabroy\client1`
		- Passowrd: Password1
		- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211005012636.png]]
		- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211005012820.png]]
#### View DC1 info and make changes
-Note DC1 is the name of the AD DC server on VM Server 2019
-We want to use the Windows Admin Center on VM Windows10 to Make changes to VM Server2019
- Click on DC1
- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211005012941.png]]
##### DC1 Overview Windows
-  ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211005013149.png]]
##### DC1 Files to create a new file 
-  ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211005013404.png]]
-  Create a new file named *test_windows_admin_center*
- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211005013518.png]]-  
###### Verfiy if the test folder is really created--go on to VM Server2019
- from VM Server2019
- Go to File explorer and to the location of the created test folder
- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211005014109.png]]
### Establish LAN segment,
- VMware-->VM-->Settings
- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211001133749.png]]


### Bridge conenction : but not automatic
- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211001140624.png]]




# Week 3 lab
### Documentation 
- https://www.techrepublic.com/article/11-powershell-commands-to-use-in-managing-active-directory/
- 

---
# [[2021-09-17]]
- Core: no gui
```bash
diskpart /?
# useless functions
#instead use

$ diskpart [ENTER]
diskpart> help
diskpart> create /?
$diskpart> create partition /?

$diskpart> create partition primary size=15000
$diskpart> list part
$diskpart> select part 1
$diskpart> format fs=ntfs label="francis" quick
$diskpart> list part

$diskpart> select part 2
$diskpart> format fs=ntfs label="houda" quick

$diskpart> select part 1
##msg part 1 is active
$diskpart> assign letter = E

$diskpart>select part 2
$diskpart>assign letter  = H
$diskpart>exit

C:\>E
E:\>ls
E:\>dir /?
E:\>dir /w
E:\>dir

```

disk: partition
	- primary (max 4; min 1)
	- extended (max 1; min 0)
		- disque logique (au choix du client)
- partition =/= (not equal) to system de fichiers (NTFS)


### sharing a folder
- create a partition called Z
- select Z
- mkdir genocide --create a folder called genocide (prof's example)
```
>Z:\>netshare help
Z:\>net share bobo=z:\genocide

Z:\>net share
Z:\>net share list
```
		

### setting up ip for Core (to have access to internet)
Internet
	- Core (sans GUI) = interface en lan segment; **ip: 10.4.128.200/24**
		- DHCP
		- DNS
		- ADDS
		- Routage
	--> gestion
		-sconfig
		-rsat
		- client w10
			- remote server administration
			- toolkit
**On a laptop, when you put on Bridge, you are auto-bridge (to wifi), to remediate, go into Network Bridging and deselect auto-bridge**

# Performing Windows Server initial configuration using Server Configuration
The following section explains the initial configuration of Windows Server 2019 Standard (Server Core) using Server Configuration.

### Changing the server name
To change the server name, as in Figure 4.36, take the following steps:
1. Enter 2 as a selected option and press Enter.
2. Enter the new server name and press Enter.
3. In the Restart dialog box, click Yes to restart the server:
![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211004011446.png]]
4. Your server will restart so it can apply the server name change.

Now let's learn how to join the server to a domain.

###  Joining the domain
Before joining the domain, take into consideration the notes provided earlier, when we
were performing configuration using Server Manager. To join the domain
1. Enter 1 as a selected option and press Enter.
2. To join your server to your organization domain, enter D and press Enter.
3. Enter your organization domain and press Enter.
4. Enter the authorized domain user and press Enter.
5. Enter the password and press Enter.
6. In the **Change Computer Name **dialog box, click **No** when asked to change the
name of your server:
![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211004011648.png]]

### Remote Desktop 
p.147

### Setting up the IP address
To set up the IP address, as in Figure 4.39, take the following steps:
1. Enter 8 as a selected option and press Enter.
2. Enter the number of the network adapter that you want to set up the IP address
for and press Enter.
3. Enter 1 in the sub-menu to set the network adapter address and press Enter.
4. Enter S for the static IP address and press Enter.
5. Enter the static IP address and press Enter.
6. Enter the subnet mask and press Enter.
7. Enter the default gateway and press Enter.
8. Enter 2 in the sub-menu to set the DNS servers and press Enter.

9.Enter the new preferred DNS server and press Enter.

10.  In the Network Settings dialog box, click OK to close it.

11. Enter the alternate DNS server and press Enter.

12. Enter 4 in the sub-menu to exit and Return to Main Menu:
![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211004012010.png]]



powershell
```bash
powershell
Set-NetFirewallProfile -Profie Domain,Public,Private -Enabled false

exit

```
---
Tags: 

Reference:

Related:
- 

file share```

file share on DemoCore
```bash
net help share
net share partage_core=c:'\partage
```

'
fffds