---
tags: 📝️/🌱️
aliases: 
  - 
cssclass: 
---

#### [[020 School/Fall 2021/F21 serveur windows/Intra]]

---

### Core

- Deactivate firewall
	
`sconfig`
- change name
- change domain
![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211102044106.png]]

![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211102044216.png]]

- change ip address
	- select 8 ->1 -->1 -192192-
	- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211102044506.png]]
	- DEFAULT GATEWAY: 192.168.14.1
	- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211102044832.png]]

- add DNS (DNS for core = IP for DC)
	- Select 2 (set DNS Servers)
	- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211102045810.png]]

- exit sconfig 
	- choose 15 (exit command line)

- Test 
	- ping DNS 



### Server DC
- Put on lan segment
- disable firewall
- Add roles
	- ADDS
	- DNS will be added on its own later
	- DHCP
	- File and Storage Services
		- File and iSCI Services
			- [] DFS Namespace
			- [] DFS Replication
			- [] File Server Resource Manager

- Restart
- Promote to ADDS
	- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211102055925.png]]
- Restart

#### OU
![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211102062352.png]]

![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211102062537.png]]
- Create UO (folders)
	- create user
		- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211102063501.png]]
		- put user cannot change passwrod
	- create group in a sub-OU
		- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211102063709.png]]
		- create user within the group: double click on group created
			- in **Members** tab: click on ADD (add userIT as part of this group)
			- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211102063957.png]]
			- Adding permission for grDelegation
				- **Member of** --> Add --> Advanced --> Find Now
				- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211102064507.png]]
				- **Domain Admin** can do lots of things
				- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211102064645.png]]
		- Delegation of control (delegation AD) for grDelegation
			- right click on OU
			- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211102064842.png]]
			- add :grDelegation
			- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211102064935.png]]
			- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211102065035.png]]
			- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211102070428.png]]

#### DHCP
- flag--complete DHCP configuration (after install)
	- Commit --> Done
- Tools--> DHCP
	- domain-->IPv4--> left click--> new scope
	- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211102065532.png]]
	- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211102065642.png]]
	- enter the range : only last part of IP changes
		- length of 24
		- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211102065826.png]]
		- you could add an exclusion from 120 to 129 (those won't be used)
		- **IP address for Router  would be core serer address!!!** (in the instrucctions)
			- use the Core server IP--> ADD
			- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211102070252.png]]

### Windows 10 Client
- About 
	- Rename this PC: Client
- Disable Firewall
- DHCP
- put on lan segment
-  check with ipconfig /all in cmd

#### ADD to domain
- ping Sophie.local
- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211102070647.png]]
- About about --> Advanced sys settings --> computer name --> change
- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211102070833.png]]
- Domain: Sophie.local
	- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211102070910.png]]
	- Next
	- administrator@Sophie.local
- Restart
	- login with user **boss** 
		- Password1
- go in AD_demo
	- you can now see **Client ** in Computers

### RTR
- copy DC (clone)
- Put in in lan segment
- Add a network adapter card
	- put on bridged
- configuration pannel-->network settings --> static IP (for ETHERNET0!!)
	- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211102061431.png]]
---4
Tags: 

Reference:

Related:
- ,