---
tags: 📝️/🌱️
aliases: 
  - 
cssclass: 
---

# [[F21 Windows Serveur Notes]]

---

<++>

---
Tags: 

Reference:

Related:
- 
# My notes
### Understanding the DC
DC is a server that is responsible for securely authenticating users to
access resources in an organization's network. In Windows Server
2019, there are no primary and backup approaches used—instead, numbers are used next to DCs to identify priorities (for example, DC1 and DC2):
![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211004215405.png]]
Note: A server that has joined a domain in an organization's network is
considered a member server.
**The DC is responsible for granting access to domains.**

### Understanding the domain
A domain is a logical grouping of users, computers, peripheral devices, and network
services. From the perspective of network architecture, usually, domains are centralized network environments where authentication is governed by a DC. In Windows Server- based networks, the domain is powered by the **AD DS role**. The following are steps to set *Active Domain Directory Domain Services Configuration Wizard* in which the domain is being set:
![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211004215700.png]]
You must understand that there is a profound difference in the meaning
of:
- domain in the context of a directory domain or a domain server:
		- **means a database of users, servers, devices, and resources within a specific collection of such things.**
VS
- domain name:
	- **logical naming system that governs the internet, including web servers and websites**

**Several domains come together to make up a tree domain**

### Understanding the tree domain
In an AD structure, a tree domain is in fact comprised of one or more domains. Domains in a tree are linked through transitive trust. 
-With transitive trust, if A trusts B, and B trusts C, then A trusts C. 
- That said, in a tree domain, when a new domain joins an existing tree, then
the new domain automatically trusts all existing domains in the tree.
Similar to adding a domain, the tree domain is configured during the Promote this server to a domain controller process
![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211004220148.png]]

**When several tree domains come together, we have a forest**

### Understanding the forest
As you know, in real life, a forest consists of trees. Likewise, in AD, a forest consists of one tree domain or a collection of tree domains. 
- From that, it can be concluded that the tree domain actually represents a domain, which, if it is a root domain, represents the forest.
- Just like that, a forest is a domain too. Isn't that a closed circle?
To set up a forest in Windows Server 2019, as was the case with tree domains, use the
Active Directory Domain Services Configuration Wizard
![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211004220516.png]]
**A level below the tree domain represents the child domains**

### Understanding the child domain
To understand the child domain, let's illustrate it with the example from Figure 5.7.
Dautti.local and ITTrainings.local are both tree domains; however, Dautti.local
represents a forest since that is the root domain. From that, Programming.Dautti.local
represents a child domain of the Dautti.local tree domain.
To set up a child domain in Windows Server 2019, you can use the Active Directory
Domain Services Configuration Wizard
![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211004220641.png]]

### Understanding operations master roles p.143
Earlier in the Understanding the domain section (see Figure 5.3), we created the root
domain, Dautti.local , which actually represents a forest. In fact, in this example,**the
machine that hosts the Dautti.local forest is actually a DC for that particular network**.
- the root domain such as Dautti.local is actually the master schema and the domain naming master in the whole forest (that is, Dautti ). Dautti.local and ITTrainings.local are both tree domains in a forest and, as such, they have their own RID masters, PDC emulators, and infrastructure masters
- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211004221019.png]]
- 
### Difference between Workgroups and domain
To better illustrate the difference between domain and workgroup, let's consider network architectures such as Peer-to-Peer (P2P) networking and the client/server. The following table shows the comparison between domain and workgroup:
![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211004221103.png]]

In a Windows network, a domain is a group of server computers that share a common user account database. A user at a client computer can log in to a domain to access shared resources for any server in the domain. Each domain must have at least one server computer designated as the domain controller, which is ultimately in charge of the domain.

Most domain networks share this work among at least two domain controllers, so that if one of the controllers stops working, the network can still function.

A peer-to-peer network can’t have a domain because it doesn’t have a dedicated server computer to act as a domain controller. Instead, computers in a peer-to-peer network are grouped in workgroups, which are simply groups of computers that can share resources with each other. Each computer in a workgroup keeps track of its own user accounts and security settings, so no single computer is in charge of the workgroup.

To create a domain, you have to designate a server computer as the domain controller and configure user accounts. Workgroups are much easier to administer. In fact, you don’t have to do anything to create a workgroup except decide on the name you want to use.

Although you can have as many workgroups as you want on a peer-to-peer network, most networks have just one workgroup. That way, any computers on the network can share resources with any other computer on the network.

One of the most common mistakes when setting up a peer-to-peer network is misspelling the workgroup name on one of the computers.

### Understanding namespaces
In Figure 5.9, Dautti.local actually represents a forest and a root domain at the same
time, whereas Dautti.local and ITTrainings.local are actually tree domains in the
aforementioned forest. Furthermore, the Dautti.local tree domain contains a child
domain such as Programming.Dautti.local . From that, it is obvious that the child
domain and the tree domain share a common namespace within a forest (that
is, Programming.Dautti.local ). This is known as a contiguous namespace:
![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211004221442.png]]

### Understanding DNS
The DNS concept dates from the 1960s, also known as the ARPANET era. At that time,
scientists engaged in the ARPANET project were trying to find a way of memorizing names instead of IP addresses.
The nature of a DNS is that it has a tree structure (hierarchical), where each branch
represents the root zone and each leaf has zero or more resource records. 
Each zone can represent a root domain or multiple domains and sub-domains. 
A domain name consists of one or more parts, known as labels, and are separated by a period (for example, packtpub.com ). 
DNS is maintained by a database that uses distributed clients/server architecture where network hosts represent the servers' names. 
The following steps illustrate how the DNS works:
1. If you enter www.packtpub.com in the browser's address bar and press Enter,
your computer's browser will make a request on the internet to access the
www.packtpub.com website.
2. The very first server that the browser runs into is the recursive resolver, which, in
most cases, may be provided by your Internet Service Provider (ISP).
3. The recursive resolver will then contact the root servers that are scattered all over
the globe and that contain information about top-level domains; in our example,
it is .com .
4. The top-level domains will provide the DNS information to the recursive
resolver.
5. Once the recursive resolver receives the information from top-level domains, it
will then contact the domain name server, packtpub.com . Using the domain
name server's local DNS, it will try to figure out the IP address.
6. Once it learns the web server's IP address, then the recursive resolver provides
that IP to your computer's browser in order to access the web server content via
its newly accustomed IP address.

### What are OUs? p.175
As mentioned earlier, to ease the administration of its objects, AD uses OUs. In general, users, groups, computers, and other organizational units are placed within OUs. 
Usually, organizations create OUs to mirror their organizational business structures. Regardless of the number of tree domains in a forest, each domain can have its own OU hierarchy (see Figure 5.16):
![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211004221941.png]]

To make it clear what the OUs are, try associating them with the concept of folders in File Explorer. Now, let's understand what default containers are.
#### Understanding default containers
Once the server gets promoted to a DC, several default containers are created, as shown in Figure 5.17. These default containers are unique because they cannot be renamed, deleted, created, or associated with a Group Policy Object (GPO):
![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211004230026.png]]

#### Understanding hidden default containers
Not every default container is needed for a system admin day-to-day job! Because of that,by default, there are hidden containers too. One reason why these containers are hidden is to stop the AD users and computer consoles from looking messy. However, it may seem that the security part is the biggest reason why there are hidden containers in AD.
To unhide these hidden default containers, enable the Advanced Features option from the View menu, as shown in Figure 5.18
![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211004230119.png]]
#### Uses of the default containers
The following are simple uses for some of the default containers in Windows Server 2019:
- *Computers* is a default container for upgraded computer accounts.
- *Domain Controllers *is a default container for DCs.
- *ForeignSecurityPrincipals* is a default container for **Security Identifiers  (SID)**.
- *Keys* is a default container for key objects.
- *LostandFound* is a default container for orphaned objects.
- *Managed Service Accounts* is a default container for managed service accounts.
- *Users* is a default container for upgraded user accounts.

#### Delegating control to an OU
Knowing that OUs facilitate the organization of AD objects, then whenever you want to
grant permissions to a certain user or a group of users in AD, you can do that via the
delegation of control to an OU. However, it is required that, before assigning permissions to a user or group of users, they need to be moved into an OU (see Figure 5.19):
![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211004230334.png]]

# [[202108310819]]

## Serveur Wind2k19
###  Serveur autonome
- service annuaire: comment els info de sécurité
	- pour les usagers, les groupes, les partages, les périphériques etc
	- permissions (ntfs, partages, imprimantes)
	- privilèges

###  Données Active Directory (AD)
- structure logique et physique
- logique = domaine, arbre de domaine, unité d'organisation
- physique = aide à la communication et qualifier les frontières, 
	- sous-réseaux (range d'adresse et leurs masques, )
	- sites (contients sous réseaux et configurer les accès)
		- avoir plusieurs serveur directory: permet de faire la récupération
	- [active directory vs UO](https://www.varonis.com/blog/the-difference-between-organizational-units-and-active-directory-groups/)
		- Active Directory groups are used to **assign permissions to company resources**. As a best practice, you place users into groups and then apply the groups to an access control list (ACL).
		- It’s quite typical to have your AD groups mirror your company hierarchy (e.g., a group for Finance, Marketing, Legal, etc.).

### Unité d'organisation (UO)
- sous-groupes permettant de représenter la structure de l'entreprise
- conteneur pour d'autres objets--doivent être enfants du même domaine (ex.: enfants du même domaine *étudiants*)
	- side notes: une domain est un conteneur de 
	- comptes (usagers et groupes)
	- partages
	- unité d'organisation
	- ordinateur
	- ex:
		- gabroy.inc
		- étudiants
		- professeurs
		- admistration
		- support 
		- registrariat
	- see graph
	- 

#### Raisons d'utliser UO:
- recréer la structure de l'organisation
- associer des régles de sécurité (gpo)
- associer des régles de sécrutié (gpo) à de plus peties ensembles
- plus peties ensembles sont plus faciles à gérer = plus efficace
- délégation de l'administration vers les unités d'organization (UO); granularisation de l'administration AD
---





# [[202109070832]]
## CSV
- import csv file 

## Powershell
`commande 1 > fichier1.text`
- redirection: 
	- creates a file if it doesn't exist
	- or, overwrite the content if file exists
`command 1 >> "some content"`
- adds content to the end of the file without overwritting it

Sept 10, 2021
```bash

Get-Command
Format-Table
More-->Terminal

Get-Service -Name (w32time).Stop
(w32time).Stop

Get-Module
```
https://docs.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2012-r2-and-2012/ff799054(v=ws.11)

https://docs.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2012-r2-and-2012/ff799054(v=ws.11)


```bash
Get-AdUser -Filter(Name -eq pierreg)

Get-AdUser -Filtrer Admin

net help
##Net is an old commmand

Get-ADUser -Identity pierreg
###gives info on user, full name
### SID: is the name through which the system uses to recognize you

Get-ADUser -Identity sophiez -Properties
Get-ADUser -Identity sophiez -Properties *
# CN=sophie, UO=administration, DC=gabroy, DC=local

$Sophie = Get-ADUser -Identity sophiez -Properties *
Sophie|Select-Object -Properties 
## get help Select-Object

Get-PSProvider
```




Visual Studio code powershell extension: ps1 (double check)

Wireshark on Linux
```
wireshark -i
```


---
# [[2021-09-17]]

Internet
	- Core (sans GUI) = interface en lan segment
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