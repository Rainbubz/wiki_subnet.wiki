---
tags: 📝️/🌱️
aliases: 
  - 
cssclass: 
---

#### [[F21 Resaux locaux class notes]]

# Index class notes
- [[F21 Resaux locaux class notes#Friday Sept 10 2021]]
- [[F21 Resaux locaux class notes#2021-09-13]]
- [[F21 Resaux locaux class notes#2021-09-20]] Review for Intra (20%)

---
<<<<<<< HEAD
# [[2020-08-23]]
week 1 and week 2
[[ITN_Module_1__etudiants.pdf]]

# [[2020-08-30]]
week 2
[[ITN_Module_2_etudiants.pdf]]

=======

# [[Friday, Sept 10, 2021]]

# [[2020-09-07]] monday schedule
- [[ITN_Module_3_etudiants.pdf]]
- [[ITN_Module_4_etudiants.pdf]]

### Lab: Packet Tracer & TP
- Packet Tracer Exercises:

- 4.6.5
	- 4.7.1
	- 4.7.2
- Travaux Pratique
	- 4.6.6

# [[Friday, Sept 10, 2021]]
### Documentation
- [[ITN_Module_5_etudiant.e 1.pdf]]

- ![[Pasted image 20210926222639.png]]

### Conversion between hexa, decimal, binary
	
| a   | b   | c   | d   |
| --- | --- | --- | --- |
| 8    | 8    |  8   |8     |
	
- 2^8 = 256 possibilities
- from 0-255
	
#### Binary to decimal
| 1   | 1   | 1   | 0   | 0   | 1    | 1   | 1*   |
| --- | --- | --- | --- | --- | ---- | --- | --- |
| 128 | 64  | 32  | 16  | 8   | 4 | 2   | 1   |
| 2^7 | 2^6 | 2^5 | 2^4 | 2^3 | 2^2  | 2^1 | 2^0    |

- * odd numbers will always end in 1
- * even number will always end in 0

---

| 1   | 0   | 1   | 1   | 0   | 0   | 1   | 1   |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 128 |     | 32  | 16  |     |     | 2   | 1    |

-converting 10110011 into decimal is 128+32+16+2+1 = 179


#### Binary to Hexadecimal

231 in hexa is 


| 1110     | 0111    |
| -------- | ------- |
| 8+4+2 =E | 4+2+1=7 | 

en hexa: E7

14*16^1 +7*16^0


| 1   | 0110     | 0101  |     |
| --- | -------- | ----- | --- |
|   | 8+4+2 =E | 4+1=5 |     |

rewrite it: 
| 0001 | 0110   | 0101  |     |
| ---- | ------ | ----- | --- |
| 1    | 4+2 =6 | 4+1=5 |     |
|      |        |       |     |
165 en hexa

#### Hexa into decimal

##### option 1: adding  base 16 (need calculator)
165 hexa into decimal
1x16^2 + 6x16^1 +5x16^0 = 

##### option 2: convert into binary, and adding base 2
- 165 in hex



| 1         | 6          | 5          |
| --------- | ---------- | ---------- |
| 0001      | 4+2 = 0110 | 4+1 = 0101 |
| 0001      | 0110       | 0101       |
| 11,10,9,8 | 7654       | 0123       |
|           |            |            |




- F8FB conversion


| 1    | 1    | 1    | 1    | 1    | 0   | 0   | 0   | 1   | 1   | 1   | 1   | 1   | 0   | 1   | 1   |
| ---- | ---- | ---- | ---- | ---- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2^15 | 2^14 | 2^13 | 2^12 | 2^11 | -   | -   | -    | 2^7 | 2^6 | 2^5 | 2^4 | 2^3 |  - | 2^2 | 2^1 |


#### Power of 2: times 2 each time

| 1   | 2   | 4   | 8   | 16  | 32  | 64  | 128 | 256 | 512 | 1024 | 2048 | 4096 | 8192 | 16484 | 32768 | 
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | ---- | ---- | ---- | ---- | ----- | ----- |


#### Exercises
![[Pasted image 20210926222738.png]]
![[Pasted image 20210926222804.png]]


### Cables and ip address
-Connection cable
	- DCE: C means this side is for the clock
		-synchro des bits pour les donnees
	- DTE: side not connected to clock
	
	
```
192.168.12.0
subnet mask: 255.255.255.0
default gateway: 192.168.12.1

```
### Cable droit vs Croisse
#### host to peripherique reseau : DROIT (two diff machines) Droit=Diff
pc-swtich : droit
swtich to swtich : droit
swtich to pc : droit
pc -router : droit


#### host to host, swtich to swtich, router to router: CROISE (similar peripheriques)
router- router : croise (ideally droit)
pc-pc: croise (each has a network card)

deux machine differente(diff NIC cards): droit
![[Pasted image 20210927044925.png]]


#### Renversement: establish connection with a router or port of swtich
---
# [[2021-09-13]]

### chapitre 6
[[f21_cisco_csna1_reseaux_locaux6.pdf]]
- CSMA/CD : CD stands for collision detection
	- when collision happens, there  is a signal, and the signal is re-emited 
- ring formation: old
- Bus formation : old
- at school we have a start formation

- trame:
	- needs to be minimum 64 octet
	- can calculate using CRC at the end OR using its size
	- debut----->paquet IP--------> FIN--CRC
						- segment
							- data

### Chapter 7
[[f21_cisco_csna1_reseaux_locaux7.pdf]]
- Hexadecimal notations
	- use 0x04 or 04H to express 04 as a hexa
	- (using 0x or H notation)
- ipconfig /all
	- MAC addresses from the lab at school: should all start with the same thing because they were ordered in batch and made from the same manufacturer
	- MAC: 
		- first part is the same from the manufacturer
		- second part: id your device
		- 
	- command `arp -a`: shows you a table ip with their corresponding MAC
```bash
arp -a
```

- Addresse diffusion:
	- when commutateur receives an addresse of diffusion, it will send it to all devices (except the source device)
	- when a router receives a diffusion for a DHCP, it does nothing
	- a router is configured as a diffusion relay, it will take the diffusino addresse and send it to the DHCP as a monodiffusion
		- this reduces unwanted noises and interferences of broadcasting the message 
- Monodiffusion inconnue:
	- If there is an addresse that is not listed in the table of MAC (unknown addresses), the commutateur (switch) will send it to all except the missing device


Configuring a nettwork 
PC-_____>Router0--------->Router 0
conf t
interface g0/0/0
ip add 192.168.14.2 255.255.255.0 (255.255.252 means a smaller network)

interace g0/0/0/0
ip add 192.168.14.1 255.255.255.252

255.255.255.252 means:
- 255 is 11111100
- 2^2-2=2 left
---
# [[2021-09-20]]
## Intra (20%) Review
![[board_review_IMG_20210920_135221046.jpeg]]
![[written_review_IMG_20210920_141946465 1.jpeg]]
![[written_review_IMG_20210920_141954337 1.jpeg]]

- cable droit : c'est sur deux ordi pareilles; pc and switch; pc and router
	-  switch c'est un port de switch, c'est pas une carte réseaux
- croissé: pc avec carte reseau avec un routeur; entre deux routeurs


copy -run -start permanent config on switch
no-ip domain lookup (when you a type help avoid you)

configure connect copy
r st



## Netacad
- [[Exam chap1-3 FR.pdf]]

[[Exam chap1-3 FR.png]]
[[CHAP 4-7 EXAM FR.png]]

- [[chap 4-7 EXAMEN FR.pdf]]

- [[Examen Prep 1-3 from Seb.pdf]]

- [[Examen Prep 4-7_from Seb.pdf]]


## Lab Corrige chap 1-7

- [[2.3.8 Lab - Navigate the IOS by Using Tera Term for Console Connectivity - ILM.pdf]]
- [[2.9.2 Lab - Basic Switch and End Device Configuration - ILM.pdf]]
- [[3.0.3 Class Activity - Design a Communications System - ILM.pdf]]
- [[3.4.4 Lab - Research Networking Standards - ILM.pdf]]
- [[3.7.9 Lab - Install Wireshark - ILM.pdf]]
- [[3.7.10 Lab - Use Wireshark to View Network Traffic - ILM.pdf]]
- [[4.6.6 Lab - View Wired and Wireless NIC Information - ILM.pdf]]
- [[7.1.6 Lab - Use Wireshark to Examine Ethernet Frames - ILM.pdf]]
- [[7.2.7 Lab - View Network Device MAC Addresses - ILM.pdf]]
- [[7.3.7 Lab - View the Switch MAC Address Table - ILM.pdf]]

## Intra Review

### Exam summary
`show ip interface brief` afficher etat des interfaces de peripheriques (conditions des interfaces de commutation)
- `ipconfig` verifier les propriete TCP/IP sur un host
- `ipconfig /all` show Ipv4 and MAC from PC 
	- `ping [IPv4]` from PC; switch will store source MAC address (from PC0) and its port
	- `show mac-address-table` on PC0 Terminal show two MAC entries (dynamic)
		- the MAC that doesn't belong to PC0 should be destination MAC address : 10.1.1.5 and port Fa0/11
- `ping` tester connectivite de la couche 3
- `traceroute` tracer le chemin reseau de la source à la destination
- `show running-config`  (content in memoire vive) or `show startup-config`(show contents NVRAM --memoire vive non volatile, dans le config fichier) or `show ip interface brief`: put in enable mode, show ip adresse of interface virtuelle du switch SVI
	- premiere partie show : commande
	- deuxieme partie: running-config est le mot clé (specifie ce qui doit être affiché en tant que sortie de la commande show
- `copy running-config startup-config` : le contenu de la conf en cours remplace le fichier de configuration initiale stock/ dans la m/moire vive non volatile. Le fichier de config redémarre
- `copy startup-config running-config` : restart router without saving config in progress; ne remplace pas le fichier de config en cours par le fichier de config stocké dans la mémoire vive non volatile; elle ne fait qu'ajouter ce fichier
- `service password-encryption`

- Encapsulation TCP/IP quand PC envoie donnees sur le reseau: NITA, Network Acces, Internet, Transport, Application
	- couche transport envoie des segnment a la couche Internet, qui envoie des paquets a la couche reseau (network access), ce qui cree es trames pour convertir les trames en bits. Les bits sont diffusés aux supports réseaux. 

| N  🚥                      | I 🌎     | T 🚕     | A 🍎          |
| -------------------------- | -------- | -------- | ------------- |
| Network Access             | Internet | Tranport | Application🍎 |
| physique: Bits, data:Trame | Paquet   | Segment  | Données       |
|                            |          |          |               |

![[Pasted image 20210927041332.png]]

![[Pasted image 20210927041615.png]]

![[Pasted image 20210927042328.png]]
- switch en tant que peripherique de couche 2, n'a pas besoin de adresse IP pour transmettres des trames aux periphériques connectes. MAIS, pour acceder au commutateur à distance via le reseau, il doit comporter une addresse de couche 3 (network layer); ip adresse must be applied to a virtual interface instaed of a physical one. 
![[Pasted image 20210927042606.png]]
![[Pasted image 20210927042620.png]]
![[Pasted image 20210927042655.png]]
![[Pasted image 20210927042728.png]]
![[Pasted image 20210927044520.png]]
![[Pasted image 20210927044555.png]]
![[Pasted image 20210927044810.png]]
![[Pasted image 20210927050652.png]]
- Bande passante : de couche physique OSI--capacité pour transporter des donnees
- ![[Pasted image 20210927050832.png]]
- ![[Pasted image 20210927051023.png]]
- ![[Pasted image 20210927051231.png]]
- ![[Pasted image 20210927051447.png]]
- ![[Pasted image 20210927051835.png]] lineconin
- Telnet accede a un peripherique reseau via !'interface virtuelle configuree avec la commande `line VTY`. Le mot de passe configure est requis pour acceder au mode d'execution utilisateur. Le mot de passe configure avec la commande `line console O` est requis pour pouvoir acceder via le port de console, et les mots de passe `enable` et `enable secret` sont utilises pour acceder au mode d'execution privilegie. 
- ![[Pasted image 20210927052456.png]]
- ![[Pasted image 20210927052541.png]]
- ![[Pasted image 20210927052703.png]]
- ![[Pasted image 20210927052741.png]]
---
- ![[Pasted image 20210927053022.png]]
- ![[Pasted image 20210927052843.png]]
- mode exec utilisateur, `enable` mode privilegie, `config t` mode config globale, `line console 0` configurer le terminal de un commutateur avec un mot de pass

- [[Pasted image 20210927054134.png]]

- ![[Pasted image 20210927054212.png]]

- ![[Pasted image 20210927054442.png]]
- ![[Pasted image 20210927054748.png]]

### chap 1
- Representation of reseau
	- port and interface are terms used interchangeably
		- carte reseau (NIC)
		- port physique
		- interface
	- ![[Pasted image 20210926195641.png]]
	- ![[Pasted image 20210926195757.png]]
- Reseau local (LAN) VS Reseau etendu (WAN)
	- ![[Pasted image 20210926195903.png]]
	- ![[Pasted image 20210926195938.png]]



### Interconnexion des sytemes ouverts (OSI) VS TCP/IP model
- ![[Pasted image 20210926225847.png]]
- ![[Pasted image 20210926225859.png]]
- ![[Pasted image 20210926230212.png]]
#### MODEL OSI

|1 Please🚥   |2 Do🚥  |3 Not🌎 |4 Throw🚕 |5 Sausage🍎 |6 Pizza🍎 |7 Away🍎  |
| -------- | --------- | ------- | --------- | ------- | ------------ | ---------- |
|Physique|Data Link|Network🌎 |Transport|Session🍎|Presentation🍎|Appliation🍎 | 

- physique, data link, network, transport, session, presentation, application
- - ![[Pasted image 20210926194337.png]]
- ![[Pasted image 20210926194751.png]]
- ![[Pasted image 20210926230326.png]]
#### MODEL TCP/IP
| N  🚥                      | I 🌎     | T 🚕     | A 🍎          |
| -------------------------- | -------- | -------- | ------------- |
| Network Access             | Internet | Tranport | Application🍎 |
| physique: Bits*, data:Trame | Paquet*   | Segment*  | Données*              |
*UDP associated to each layer

![[Pasted image 20210926230337.png]]
#### Comparaison OSI et TCP/IP
- OSI : divides la couche acces reseau et couche application du TCP/IP en plusieurs couche
- TCP/IP ne spécifie pas les protocoles à utiliser lors de la transmission sur un support physique
- Les couches OSI 1 (physical)  et 2(data link) traitent des procédures nécessaires
	- à l'accès aux supports et 
	- des moyens physiques pour envoyer des données sur un réseau
- ![[Pasted image 20210926231551.png]]
- ![[Pasted image 20210926230445.png]]

- ![[Pasted image 20210926222503.png]]
- ![[Pasted image 20210926222610.png]]
- ![[Pasted image 20210926223055.png]]
- ![[Pasted image 20210926223158.png]]
- intranet, extranet, then the internet
	- ![[Pasted image 20210926200058.png]]
- Architecture
	- tolerance aux pannes, evolutivite, qualite de service (QoS), securite
	- ![[Pasted image 20210926200204.png]]

### chap 2
- Systeme d'exploitation
	- ![[Pasted image 20210926200351.png]]
	- système d'exploitation PC Vs système d'exploitation réseaux (basé sur l'interface client)
	- ![[Pasted image 20210926200658.png]]
	-  ![[Pasted image 20210926200615.png]]
- Méthode d'accès
	- ![[Pasted image 20210926200439.png]]
		- Console : port de gestion physique utilisé pour accéder à un périphérique pour assurer la maintenance (initial config) (cable console--looks like VGA huge, blue)
		- Secure Shell (remote CLI connection with périphérique par le biais d'une interface virtuelle--PuTTY-- sur un réseau )
			- PuTTY: programmes d'émulation de terminal pour se connecter à un périphérique réseaux (thorugh port console, SSH or TelNet)
			- other: Tera Term, SecureCRT
			- ![[Pasted image 20210926201125.png]]
			- PuTTY setup
				- SSH (connection type)
				- TCP/ IP : 
					- TCP port #: 22 , 
					- Service: SSH
					- SSH Version: SSH2
					- Protocol : UNSPEC
		- Telnet : remote CLI connection, non sécurisée sur un périphérique
	- CLI
		- ![[Pasted image 20210926200552.png]]
		- ![[Pasted image 20210926200615.png]]

- Mode d'execution utilisateur
	- Identifier à l'invite CLI qui se termine par le symbole >
	- access limited number of commands


```md
Router>
Switch>
```

- **Mode d'execution privilégié**
	- access tous all commands and functions
	- Identifier à l'invite CLI qui se termine part le symbole #
	- Pour passer du mode utilisateur au mode privilégié, utiliser la commande `enable`
	- ![[Pasted image 20210926203054.png]]

```md
Router#
Switch#
```

```
Switch> enable
Switch#
```

- **Mode configuration globale**
	- pour accéder aux options de config sur device
		- `Swtich(config)#`
		- pour l'activer, utiliser `configure terminal` = `conf t`
	- pour quitter le mode de config globale et revenir en mode d'exécution privilégié, use `exit`
	- ![[Pasted image 20210926203217.png]]
- **Mode de configuration de ligne**
	- pour configurer l'acces par la console, par SSH ou Telnet, ou acces AUX
		- `Swtich(config-line)#`
	- Pour entrer et sortir du mode de configuration de ligne, utilisez la commande de **ligne** suivie du type de ligne de gestion. 
	- Pour retourner au mode de configuration globale, utilisez la commande `exit`.
		- ![[Pasted image 20210926203418.png]]
	- Pour revenir au mode EXEC, utiliser la commande `end` ou la combination de touch CONTROL+ z
		- ![[Pasted image 20210926203835.png]] 
```
Switch(config)#line console 0
Switch(config-line)#exit
Switch(config)#
```

```
Switch(config)#line console 0
Switch(config-line)#end
Switch#
```
- Mode de config d'interface:
	- pour configurer un port de commutateur (switch) ou une interface de routeur
		- `Swtich(config-if)#`
		- ![[Pasted image 20210926202844.png]]
	- pour passer directement d'un mode sous-config à un autre, taper la commande de mode de sous-config.
		- ex. : passer de `(config-line)#` à `(config-if)#`
		- ![[Pasted image 20210926204123.png]]
```
Switch(config-line)#interface FastEthernet 0/1
Switch(config-if)#
Switch#
```

- Syntaxe de la commande IOS
	- ![[Pasted image 20210926204432.png]]
	- ![[Pasted image 20210926204444.png]]
	- Si une commande est complexe avec plusieurs arguments, utiliser pipe symbol `|`
```
Swtich(config-if)# switchport port-security aging ( static |time time | type {absolute | inactiviy})
```

- Aide
	- `Router#ping ?`
- Rouccourcis clavier:
	- configure = `conf`
		- parce que *configure* est la seule commande qui commance par *conf*
	- configure terminal = `conf t`
```
Router#conf t
Enter configuration commands, one per line. End with CNTL/z.
Router(config)#
```
- Clavier (suite)
	- saisir KEY : affiche ligne suivante
	- Space bar : écran suivant
	- Control + C : dans mode configuration, permet de quitter le mode de configuration et retourner au mode d'EXEC privilegie
	- Control + Z : same as above
	- Control + Maj + 6 : sequence de coupure pour annuler les recherches DNS, traceroutes, pings


### Configure Périphérique
#### Nom
- entrer dans le mode configure terminal (mode configuration global); commande `hostname SW-Floor-1` (donner le nom SW-Floor-1)
	- nom: début par une lettre, pas d'espace, comporte que lettres,chiffres ou tirers, termine par lettre ou chiffre, less than 64 caracters
- Pour *supprimer le nom d'hôte configuré et renvoyer le commutateur à l'invite par défaut*, utliser la commande de config globale `no hostname`
```
Switch# configure terminal
Switch(config)# hostname Sw-Floor-1
Sw-Floor-1(config)#
```

#### Mot de passe
- most Travaux pratique utilise *cisco* ou class as password
##### Sécuriser l'accès au mode d'exécution  **utilisateur**
- `conf t`(mode config globale); `line console 0`(mode config de console); `password cisco`(mot de passe cisco; or choose Password1); `login` (activer l'accès d'exéctuion utlisateur); `end` (quitter mode conf console pour retourner au mode EXEC privilegie)
	- ![[Pasted image 20210926210536.png]]
##### Sécuriser l'accès au mode d'exécution ** privilégié ** avec un mot de passe
- `conf t`; `enable secret [password]`(write any secret password --replace it with class for example); `exit` (to return to EXEC privilegie)
- ![[Pasted image 20210926210844.png]]

##### Sécurisation de l'accès à la ligne VTY (terminal virtuel)
- Les lignes VTY activent l'accès à distance au périphérique en utlisant Telnet ou SSH. Plusieurs commutateurs (swtich) Cisco prennet en charge jusqu'à 16 lignes VTY (num 0 à 15)
- `conf t`, `line vty 0 15`, `password [pasword]` replace passwrod part with cisco; `login` (activate acces to VTY); `end` (to go back to EXEC privileged mode)
	- ![[Pasted image 20210926211701.png]]

##### Chiffer les mots de pass - encryption
- Les fichiers startup-config et running-config affichent la plupart des mots de passe en clair.
-  Pour chiffrer les mots de passe, utilisez la commande de configuration globale `conf t`; `service password-encryption`; `exit`
	-  ![[Pasted image 20210926212016.png]]
-  Utliser la commande `show running-config` pour verifier que les mots de passe sont maintenant encrypted
	-  ![[Pasted image 20210926212108.png]]

##### Messages de bannière (banniere)
- pour avertir le personnel non autorisé de tenter d'accéder à l'appareil
- **Banner MOTD (message of the day)** @ceci est un msg de connexion@
- utiliser la commande `banner motd #This is the message of the day#`; the message displayed will be 
>This is the messageof the day
- Remarque: le `#` situé dans la syntaxe de la commande est le caractère de délimitation. Il est placé avant et après le message
- ![[Pasted image 20210926212528.png]]

### Capture et enregistrement de la config dans un fichier texte ^r1chgdw
- ![[Pasted image 20210926212830.png]]
- ![[Pasted image 20210926212845.png]]

### Addressage IPv4
- addresse IPv4 : quatre nombre décimaux compris entre 0 et 255
- masque de sous-réseau IPv4 (subnet mask): valeur 32 bits--différencie la partie réseau de l'adresse de la partie hôte
	- détermine à quel sous-réseau spécifique le périphérique appartient
- Adresse de passerelle par défaut (default gateway): IP address of router que l'hôte utilisera pour accéder aux réseaux distants, y compris à Internet
- ![[Pasted image 20210926214406.png]]

### IPv6
![[Pasted image 20210926214544.png]]
- 32 valeurs hexadécimals
- 4 groups of 4 bits

### Différences entre les interfaces et ports (suports de transmission)
- distance sur laquelle les supports peuvent transporter correctement un signal
- environment dans lequel les supports sont installé
- quantité de données et débit de transmission
- coût de SUPPORT ET INSTALLATIONS
-
### Configuration manuelle des address IP (pour peripherique finaux)
- Panneau de config -> Centre reseau et partage -> modifier les parametres de la carte ->Ethernet 0 ->Right click ->properties -> propriete de connexion au reseau local
-  Panneau de config -> Centre reseau et partage -> modifier les parametres de la carte ->Ethernet 0 ->Right click ->properties -> propriete du protocole Internet (TCP/Ipv4)
 	-	![[Pasted image 20210926215519.png]]
 
 ### Configuration automatique des adresses IP (DHCP protocol)
 - Panneau de config -> Centre reseau et partage -> modifier les parametres de la carte ->Ethernet 0 ->Right click ->properties -> propriete du protocole Internet version (TCP/Ipv4) ->*obtenir une adresse IP automatiquement* et *Obenir les adresses des serveurs DNS automatiquement*
	 - ![[Pasted image 20210926215440.png]]

### Configure interface de commutateur virtuelle (switch virtual SVI)
- Pour accéder à distance au commutateur, une adresse IP et un masque de sous-réseau doivent être configuré sur l'interface SVI
- entrer la commande `configure terminal`; 
- `interface vlan1`; `ip address 192.168.1.20 255.255.255.0`
- `no shutdown` (commande pour activer l'interface virtuelle)
- ![[Pasted image 20210926215823.png]]

---
## chap 3
### Exigences relatives au protocole reseau
- Codage des messages
- format et encapsulation des msg
- taille du msg
- synchronisation
- option de remise des msg

#### Codage des msg
- conversion des info vers un autre format pour fin de transission (inverse = décodage pour interpréter l'info)
	- source (encodes) --> destination (decodes)
	- ![[Pasted image 20210926220251.png]]
	- ![[Pasted image 20210926220306.png]]
#### Format et encapsulation
- msg envoyé à destination, suit un format et structure spécifique 
- ![[Pasted image 20210926220448.png]]
- ![[Pasted image 20210926220537.png]]


#### Taille
- msg envoyés sur le réseau sont convertis en bits
- -![[Pasted image 20210926220933.png]]


#### Synchornisation du msg
- **Contrôle du flux**
- **Délai de réponse**
	- durée attende d'un périphérique lorsqu'il N'ENTENDS PAS de réponse de la destination
- **Méthode d'accès**
	- moment où un individu peut envoyer un message (peut avoir collisions)
	- protocoles proactifs: prévient les collisions
	- protocoles **réactifs** : établisent une méthode de récupération après la collision

#### Options de remise du msg
- **Monodiffusion**
	- communication à un
	- ![[Pasted image 20210926221208.png]]
- **Multidiffusion**
	- un à plusieurs, généralement pas tous
	- ![[Pasted image 20210926221225.png]]
- **Diffusion**
	- un à tous
	- Remarque: les diffusions utlisé dans les réseaux IPv4, mais pas IPv6 (uses Anycast instead)
	- ![[Pasted image 20210926221244.png]]
- ![[Pasted image 20210926221323.png]]

---
### Protocoles Réseau
- Implémenté sur les appareils dans:
	- logiciels
	- matériel
	- les deux
- Ont leur propre: fonction, format, règles
- ![[Pasted image 20210926221522.png]]
#### Fonctions
-les protocoles peuvent avoir une ou plusieurs fonctions
	- ![[Pasted image 20210926221616.png]]
#### Les réseaux nécessitent l'interaction de plusieurs protocoles
- protocole HTTP
	- Régit la manière un web server et un client interagissent (définit contenu et fomrat)
- protocle TCP
	- gère conversations individuelles
	- garantie de livraison, contrôle du flux
- Protocole Internet IP
	- fournit msg globalement de l'expéditeur au destinataire
- Ethernet
	- fournit des msg d'une carte réseau (NIC) à une ature carte réseau sur le même réseau local (LAN) Ethernet
- ![[Pasted image 20210926221946.png]]
- ![[Pasted image 20210926222002.png]]

### Suites de Protocoles réseau
- un groupe de protocoles interdépendants nécessaires pour assurer une fct de communication
- les protocoles sont affichés en termes de *couches*
	- courches supérieures
	- **couches inférieures: concernées par le déplacement des données et la fourniture de services aux couches**
	
#### Évolution des Suites de Protocoles
- **Internet Protocol Suite ou TCP/IP:** la suite de protocoles la plus courante et maintenue par Internet Engineering Task Force (IETF)
- ![[Pasted image 20210926222419.png]]
- ![[Pasted image 20210926222447.png]]
- ![[Pasted image 20210926223012.png]]
- ![[Pasted image 20210926223213.png]]


### Organisme de normalisation et normes Internet
- ![[Pasted image 20210926223639.png]]
- ![[Pasted image 20210926223654.png]]
- Normes electroniques et de communication
	- ![[Pasted image 20210926223736.png]]

---
### Interconnexion des sytemes ouverts (OSI) VS TCP/IP model
- ![[Pasted image 20210926225847.png]]
- ![[Pasted image 20210926225859.png]]
- ![[Pasted image 20210926230212.png]]
#### MODEL OSI

|1 Please🚥   |2 Do🚥  |3 Not🌎 |4 Throw🚕 |5 Sausage🍎 |6 Pizza🍎 |7 Away🍎  |
| -------- | --------- | ------- | --------- | ------- | ------------ | ---------- |
|Physique|Data Link|Network|Transport|Session🍎|Presentation🍎|Appliation🍎 | 

- physique, data link, network, transport, session, presentation, application
- ![[Pasted image 20210926194751.png]]
- ![[Pasted image 20210926230326.png]]
#### MODEL TCP/IP
| N  🚥            | I 🌎        | T 🚕       | A 🍎         |
| -------------- | -------- | -------- | ----------- |
| Network Access | Internet | Tranport | Application🍎 | 
![[Pasted image 20210926230337.png]]
#### Comparaison OSI et TCP/IP
- OSI : divides la couche acces reseau et couche application du TCP/IP en plusieurs couche
- TCP/IP ne spécifie pas les protocoles à utiliser lors de la transmission sur un support physique
- Les couches OSI 1 (physical)  et 2(data link) traitent des procédures nécessaires
	- à l'accès aux supports et 
	- des moyens physiques pour envoyer des données sur un réseau
- ![[Pasted image 20210926231551.png]]
- ![[Pasted image 20210926230445.png]]

   |
### Avantages de model en couches
- ![[Pasted image 20210926230257.png]]
---
### Encapsulation TCP/IP:
***L'encapsulation est le processus par lequel les protocoles ajoutent leurs information aux données**

- **Web server encapsulate et sends a webpage to client**
	- ![[Pasted image 20210926223351.png]]
- **Client decapsulate web page for the navigateur web**
	- ![[Pasted image 20210926223539.png]]
	
#### Segmentation des msg 
- *Separation des msg en unités plus petites*
- **multiplexage** : processus de prise de multiples flux de données segmentées et de les entrelacer ensemble.
- Avantage
	- *augemente la vitesse* : enoyer grandes quantités de données sur réseau sans attacher une liaison de communication
	- *augment efficacité*: seuls les segments qui n'atteignent pas la destination doivent être retransmis, et non l'intégralité du flux de données
	- ![[Pasted image 20210926232124.png]]

#### Séquençage (sequencage sequencing)
- *numérotation des segments afin que le msg puisse être réassemblé à la destination*
- TCP est responsable du séquençage des segments individuels
- ![[Pasted image 20210926232406.png]]

#### Unités de Données du protocole (PDU)
***L'encapsulation est le processus par lequel les protocoles ajoutent leurs information aux données**
- À chaque étape, une **unité de données de protocole (PDU)** possède un nom différent qui reflète ses nouvelles fonctions.
	- les PDU sont nommés selon les protocoles de la suite TCP/IP

| 1 Données | 2 Segment | 3 Paquet | 4 Trame | 5 Bits-flux de bits |
| --------- | --------- | -------- | ------- | ------------------- |
| Donna     | Sucked    | Patrick  | Too     | Brutally                    |

- ![[Pasted image 20210926234119.png]]
##### Example of **Encapsulation**
- Encapsulation est un processur descendant
- Le niveau ci-dessus (upper level) effectue son processus, puis le transmet au niveau suivant
	- process is repeated par chaque couche jusqu'à ce qu'il soit envoyé sous forme de flux binaire
	- ![[Pasted image 20210926234552.png]]


| 1 Données | 2 Segment | 3 Paquet | 4 Trame | 5 Bits-flux de bits |
| --------- | --------- | -------- | ------- | ------------------- |
| Donna     | Sucked    | Patrick  | Too     | Brutally                    |

- ![[Pasted image 20210926234119.png]]

##### Example de **Désencapsulation**
- les données sont **désencapsulées au fur et à mesure qu'elles se déplacent vers le haut de la pile**
- lorsqu'une couche termine son processus, cette couche retire son entête et le transmet au niveau suivant à traiter. 
	- operation repeated at chaque couche jusqu'à ce qu'il s'agit d'un flux de données que l'application peut traiterà

| 1 Reçu sous forme de bits (flux de bits) | 2 Trame | 3 Paquet | 4 Segment |
| ---------------------------------------- | ------- | -------- | --------- |
| opposite                                |         |          |           |

- ![[Pasted image 20210926235032.png]]

### Accès aux données : couches réseau (3 network layer) et couche liaison de données (2 data link)
- network layer and data link layer vont fournir l'adressage pour déplacer les données à travers le réseau
	- **Adresses source et destination de la *couche réseau**: livraison du paquet IP de la source d'origine à la destination finale
	- **Adresses source et destination de la *couche de liaison de données**: tranmission de la trame de liaison de données d'une carte d'interface réseau (NIC) à un ature NIC sur le même réseau

| 1 Physical        | 2 Data Link | 3 Network | 4 Transport | 5 Upper layers   |
| ----------------- | ----------- | --------- | ----------- | ---------------- |
| Please            | Do          | Not       | Throw       | Up               |
| Time+synchro bits | MAC (phys)  | IP(logic) | source port | encoded app data |
| Bits              | Trame       | Paquet    | Segment    | Données           |

- La façon dont ces couches gèrent l'adresage dépend du fait que la source et la destination se trouvent sur le même réseau ou si la destination se trouve sur un réseau différent de la srouce
- ![[Pasted image 20210926235935.png]]

####  la couche 3- network layer : fournira l'adressage IP 
- paquet IP contient  deux partie
	- **Adresse IP source** 
	- **Adresse IP destination** (peuvent être sur le même lien ou à distance)
	- ![[Pasted image 20210927000756.png]]
	- ![[Pasted image 20210927000710.png]]
- Addresse IP contient contient deux partie:
	- **Partie réseau IPv4** ou préfix (IPv6)
		- la partie à l'extrême gauche de l'adresse indique le groupe de réseau dont l'adresse IP est membre
		- chaque LAN ou WAN aura la même portion réseau
	- **Partie hôte IPv4** ou ID d'interface (IPv6) 
		- la partie restante identifie un appareil spécifique au sein du groupe
		- cette partie est unique pour chaque appareil ou interface sur le réseau

#####  Périphériques sur le MËME RÉSEAU😁
- la source et la destination auront le même nombre dans la partie réseau de l'adresse
- ![[Pasted image 20210927001819.png]]

| périphérique | IPv4 complet  | partie réseau😁 | partie hôte |
| ------------ | ------------- | ------------- | ----------- |
| PC1          | 192.168.1.110 | 192.168.1  😁   | .110        |
| Serveur FTP  | 192.168.1.9   | 192.168.1  😁   | .9            |
 
 
####  la couche 2 - data link layer fournira l'adressage MAC
- quand les périphériques se trouvent sur le **même réseau Ethernet**, le bloc de liaison de données (data link layer) utilise l'adresse MAC réelle de la carte réseau de destination
	- les addresses MAC sont physiquement incorporées dans la carte réseau Ethernet
		- **adresse MAC source:** sera celle de l'expéditeur sur le lien
			- ex.: source (carte réseau PC1: envoie la trame)
		- **adresse MAC de destination**: sera toujours le sur le même lien que la source, même si la destination finale est distante
			- ex.: destination (premier routeur- interface DGW recoit la trame)
		- ![[Pasted image 20210927004524.png]] for periphériques on different networks
- quand les périphériques sont sur **des résaux différents (partie réseau différente)**
	- la destination réelle (ultime) n'est pas sur le même réseau local et est distante
	- ex:
		- PC1 - 192.168.1
		- Serveur Web: 172.16.1
	- Lorsque la destination finale est distante, la couche 3 (network layer) fournit à la couche 2 (data link layer) l'adresse IP de la **passerelle par défaut locale, également connue sous le nom d'adresse du routeur**,
		- la **passerelle par défaut (DGW)** est l'adresse IP de l'interface du routeur qui fait partie de ce réseau local et sera la 'porte' ou paserrelle vers tous les autres sites distants
		- tous les périphériques du réseau local doivent être informés de cette adresse ou leur trafic sera limité au réseau local uniquement
		- une fois que la couche 2 sur PC1 est acheminée à la passerelle par défaut (Router), le routeur peut alors démarrer
		- ![[Pasted image 20210927003553.png]]
	- Adressage de liaison de données est un adressage local, de sorte qu'il aura une source et une destination pour chaque lien
		- L'adressage MAC pour le premier segment est:
			- Source ---		 AA-AA-AA-AA-AA (PC1) : envoie la trame
			- Destination --- 11-11-11-11-11 (R1-MAC de passerelle par défaut) : Reçoit la trame
	- **Bien que l'adressage local L2 (layer 2 data link MAC address) passe de lien à lien ou saut à saut, l'adressage L3 (layer 3 reste le même car il est gloabl est la destination ultime est toujour le serveur Web)** : le paquet reste le même (L3 IP packet), mais la trame change à cause du changement du L2 Header
		- ![[Pasted image 20210927004452.png]]
		- ![[Pasted image 20210927004513.png]]
		- ![[Pasted image 20210927004615.png]]
		- ![[Pasted image 20210927004636.png]]
		- ![[Pasted image 20210927004711.png]]
		- ![[Pasted image 20210927004801.png]]


## Chap 4
### Layer 1 Physique
- tranporte des bits sur le support réseau
- accepte une trame complète de la couche liaison de données (layer 2) et la code sous forme d'une série de signaux transmis au support local
- derinière étape du processus d'encapsulation
- le périphérique suivant dans le chemin d'accès à la destination reçoit les bits et re-encapsule le cadre, puis décide quoi en faire

### Norms of layer 1 physique
- ![[Pasted image 20210927005323.png]]
#### trois domaines fonctionnels
- **Composants physiques**
	- ![[Pasted image 20210927005430.png]]
- **Codage**
	- ![[Pasted image 20210927005450.png]]
- **Signalisation**
	- ![[Pasted image 20210927005536.png]]
- **Bande passante**
	- capacité d'un support à transporter des données
	- bande passante numérique mesure la quantitié de données qui peuvent circuler d'un endroit à un autre dans un laps de temps donné; combien de bits peuvent être transmis en une second
	- ![[Pasted image 20210927005742.png]]
	- **Délai**
	- **Débit**
	- **Débit applicatif**
	- ![[Pasted image 20210927005755.png]]

### Cables en cuivre
- plus courant
- couteux, facile à installer et faible résistance au courant
- cons: 
	- atténuation : plus les signaux electriques doivent circuler longtemps, plus ils sont faibles
		- peut être réduit par:
			- respect des limites de longueurs 
			- certain type de câble atténue EMI et RFI avec le blindage métallique et la mise à terre
			- diaphonie atténuée en tordant les fils de paires de circuits opposés ensemble
	- interférences de deux sources (electromagnétiques EMI et radio (RFI) et diaphonie)

### Types de câblage en cuivre
- ![[Pasted image 20210927010512.png]]
####  **Unshielded Twisted-pair (UTP) cable : paire torsadée non blindée**
- le plus courant
- terminées par connecteurs RJ-45
- Interconnecte les **Hôte avec des dispositifs de réseau intermédiaires**
- Caractéristiques
	1. gaine externe protège le fil de cuivre contre les dommages physiques
	2. paires torsadées protège des interférences
	3. isolation en plastique à code couleur isole électoniquement les fils entre eux et id 
	- ![[Pasted image 20210927011107.png]]
- Proprerties
	- ![[Pasted image 20210927011456.png]]
- Norms
	- ![[Pasted image 20210927011539.png]]
	- ![[Pasted image 20210927011557.png]]

##### **CABLES UTP DIRECTS ET CROISES**
![[Pasted image 20210927011900.png]]
#### **Shielded Twisted paire (STP) : paire torsadée blindée**
- meilleur contre bruit que UTP, plus cher
- plus facile à installer 
- terminés par RJ-45
- Interconnecte les **Hôte avec des dispositifs de réseau intermédiaires**
- caractérisques:
	- all of UTP
	2. blindage tressé ou en feuille protège contre EMI et RFI
	3. blindage en aluminum pour chaque pair de fils offre protection EMI et RFT
	- ![[Pasted image 20210927011209.png]]

#### Coaxial cable
- used in installations sans fil- fixer les antennes aux appreils sans fil
- installation d'internet par câble - câblage des locaux des clients
- ex. : BNC, N Type, F type coaxial connectors
- ![[Pasted image 20210927011310.png]]


### Fibre VS cuivre cable (UTP)
- **fibre optique est principalement utilisée comme câblage de base pour un trafic élevé, point à point**:
	- les connections entre les installations de distribution de données et pour l'interconnexion de bâtiment
- ![[Pasted image 20210927013056.png]]

### Cables en fibre optique
- Propriétés:
	-  ![[Pasted image 20210927012035.png]]
	-  used in 
		-  réseaux d'entreprise
		-  FTTH (Fiber to the home)
		-  Réseaux longue distance : pays et les villes
		-  Réseaux de câbles sous-marins
		-  ![[Pasted image 20210927012347.png]]
-  Types:
	-  Fibre monomode:
		-  très petit noyau
		-  utilise des lasers coûteux
		-  application longue distance
	-  Fibre multimode
		-  plus grand coeur
		-  use LED moins chères (tranmist at different angles)
		-  up to 10 Gbits over 550 m
	-  ![[Pasted image 20210927012245.png]]
	-  Cordons de brassage en fibre
		-  Une gaine jaune pour les câblage à fibre optique monomodes et une orange (ou aqua) pour les câbles multimodes
		-  Cordon de brassage multimode SC-SC
		-  Cordon de brassage monomode LC-LC
		-  Cordon de brassage monomode ST-SC
		-  ![[Pasted image 20210927012806.png]]
-  Connecteurs
	-  Connecteurs ST (Straight Tip)
	-  Connecteurs LC (Lucent Connector) unidirectional
	-  Connecteur SC (Suscriber Connector)
	-  Connecteurs LC bidirectionnels multimodes
	-  ![[Pasted image 20210927012525.png]]



### Supports sans fil
- Propriétés:
	- ![[Pasted image 20210927013246.png]]
- types de support sans fil
	- ![[Pasted image 20210927013341.png]]
- LAN sans fil (WLAN)
	- ![[Pasted image 20210927013415.png]]
- Summary
	- Les supports sans fil transportent à l'aide de fréquences radio et micro-ondes des signaux
électromagnétiques qui représentent les chiffres binaires des communications de données.
Le sans fil présente certaines limites, notamment en ce qui concerne la zone de couverture,
les interférences, la sécurité et les problèmes qui surviennent avec tout support partagé.
- Les normes sans fil sont les suivantes : Wi-Fi (IEEE 802.11), Bluetooth (IEEE 802.15),
WiMAX (IEEE 802.16) et Zigbee (IEEE 802.15.4).
- Le réseau local sans fil (WLAN) nécessite un point d'accès sans fil et des cartes réseau sans
fil.


## Chap 5 (see above)
[[F21 Resaux locaux class notes#Friday Sept 10 2021]]

### Binary IPv4
- binary uses 0 and 1 : bits
- chaque adresse est une chaîne de 32 bits divisée en quatre parties appelées octets
	- chaque octet contient **8 bits (1 byte**) séparé par un point
- pour faciliter l'utilisation par les utilisateurs, **cette notation pointillée est convertie en décimale pointillée**
- ![[Pasted image 20210927015610.png]]

- For G0/0/0


| 11000000 | 1010100 | 00001010 | 00000001 |
| -------- | ------- | -------- | -------- |
| 192.     | 168.    | 10.      | 1         |

- ![[Pasted image 20210927014127.png]]
- ![[Pasted image 20210927014213.png]]
- ![[Pasted image 20210927014245.png]]

### Notation de position
#### Position pour décimal : base 10
![[Pasted image 20210927014846.png]]
#### Position pour décimal : base 2
![[Pasted image 20210927015004.png]]
![[Pasted image 20210927015018.png]]

### Convertir Binarire en décimal
**Convertir 11000000.10101000.00001011.00001010 en décimal **
- ![[Pasted image 20210927015145.png]]

### Convertir décimal en binaire
- ![[Pasted image 20210927015439.png]]
- **Convertir 168 en binaire**
	- ![[Pasted image 20210927015524.png]]
---
### Hexadecimales IPv6
- il est plus facile de représenter une valeur à l'aide d'un seul chiffre hexadécimal que de quatre bits binaire
- va de 0 à 9 et A (10) à F (15)
- pour les adresses MAC Ethernet et les adresses IPv6
- ![[Pasted image 20210927015852.png]]

#### IPv6
- longueur de 128 bits (vs 32 bits for IPv4) 
 **4 bits (4 binary digits) = 1 hexadécimal digit**
	- donc, IPv6 a un total de **32 valeurs hexa** (vs 32 valeurs binaires for IPv4)
	- in following figure, **each X is equivalent to four hexadecimals**, each X is a **hextet**
		- X = 0000 to FFFF (4 hexadecimal digit)
	- ![[Pasted image 20210927020315.png]]
	
### Convertir décimal en hexadécimal
- ![[Pasted image 20210927020734.png]]
- **Convertir 168 (décimal) en hexa:
	- convertir le nombre en binaire : 168 en binaire est 10101000
	- 10101000 en deux groups de quatre chiffres est : 1010 et 1000
		- si on a 1 10101000, on aura trois groupoes: 0001 et 1010 et 1000
	- 1010 est hexadécimal A et 1000 est hexadécimal 8
	- donc 168 (décimal) est A8 (hexa)
	- ![[Pasted image 20210927020803.png]]

### Convertir hexadécimal en décimal
- ![[Pasted image 20210927021210.png]]
- **Convertir D2 en décimal**
	- convertir D2 en chaînes binaire 4 bits est : 1110 et 0010
	- 1110 et 0010 est 11100010 dans un groupe de 8 bits
	- 11100010 en binaire est équivalent à 210 en décimal, donc D2 est 210 en décimal
	- ![[Pasted image 20210927021352.png]]

## Chap 6
###  Fonction data link layer (layer 2) liaison de données
La sous couche MAC est responsable: 
- NIC card communication of peripherique final 
- error detection et rejet trames corrompues
- allow couche supérieure d'accéder au support de couche physique : positionnement et récupération des trames sur les supports - Fournisse l'accès aux support
- & encapsule les paquets de couche 3 (network layer IPv4 et IPv6) dans des trames de couche 2: ajouter une entête et une queue de trame

	- A chaque saut, un routeur exécute quatre fonctions de base de couche 2:
		- accepte une trame d'un support réseau
		- désencapsule la trame pour exposer le paquet encapsulé
		- réencapsule le paquet dans une nouvelle trame
		- transmet la nouvelle trame sur  le support du segment réseau suivant
- ![[Pasted image 20210927021502.png]]
- ![[Pasted image 20210927021845.png]]

### IEEE 802 LAN/MAN normes pour sous-couche data link layer
- IEE 802 LAN/MAN sont spécifique au type de réseau (Ethernet, WLAN, WPAN)
- Data Link layer composed of TWO sous-couche
	- **Sous-couche LLC (logical link control)**
		- communique entre le logiciel de mise en réseau sur les couches supérieures et le matériel du périphérique sur les couches inférieures
	- **Contrôle d'accès au support (MAC)**
		- responsable de l'encapsulation des données et du contrôle d'accès au support
		- ![[Pasted image 20210927022737.png]]

### Protocoles et normes de couche 2
- ![[Pasted image 20210927023154.png]]
---
### topologie physique et logiques
- ![[Pasted image 20210927023231.png]]
-  Les deux types de topologies utilisées dans les réseaux LAN et WAN sont physiques et logiques
#### topologies WAN
- point à point : liaison permanente entre deux terminaux; la plus simple et courante
	- ![[Pasted image 20210927023533.png]]
- **hub and spoke** : version WAN de la topologie en étoile, un site central connecte entre eux les sites des filiales à l'aide de liaisons point à point
- Maillée: haute disponibilité, tous les systèmes finaux doivent être connectés entre eux

#### Topologies LAN
- Les périphériques finaux des réseaux locaux sont généralement interconnectés à l'aide d'une topologie étoile ou étoile étendue. 
	- Les topologies étoile et étoile étendue sont faciles à installer, très évolutives et faciles à dépanner
	- ![[Pasted image 20210927024527.png]]
- Old topologies
	- Bus topology
	- Ring Topology
	- ![[Pasted image 20210927024553.png]]
	- ![[Pasted image 20210927024613.png]]

#### Communications de mode semi-duplex Vs duplex intégral
- Les communications de mode **semi-duplex échangent des données dans une direction à la fois**. 
	- ll est utilisé dans les anciennes topologies en bus et avec les concentrateurs Ethernet.
	- Dans les réseaux multi-accès avec gestion des conflits, tous les noeuds fonctionnent en semi-duplex
	- Exemples des méthodes de réseaux **d'accès avec gestion de conflits** : 
		- CSMA/CD pour les réseaux locaux Ethernet à topologie de bus (old technology) et 
		- CSMA/CA pour les réseaux WLAN
			- ![[Pasted image 20210927024707.png]]
	- VS (**Accès contrôlé)
		- accès déterministe ou chaque noeud a son propre temps sur le support
		- Utilisé sur les *anciens réseaux Token Ring et ARCNET*
- **Mode duplex intégral** envoie et reçoit des données simultanément
	- les commutateurs Ethernet fonctionnent en mode duplex intégral

### Trame de liaison de données
- Tous les protocoles de couche liaison de données encapsulent l'unité de données dans
l'en-tête et dans la queue de bande pour former une trame.
- La trame de liaison de données comprend trois éléments de base: 
	- **en-tête**
	- données et 
	-**queue de bande**: la partie CRC de la queue de band permet de déterminer si la trame a été modifiée durant sa transmission. Si l'intégrité de la trame est vérifiée, elle est transmise, sinon est est abandonnées 
#### Champs de trame
- ![[Pasted image 20210927025006.png]]
- - ![[Pasted image 20210927025026.png]]

- Les champs de trame incluent: les indicateurs de début et d'arrêt de trame, l'adressage, le type, le contrôle, les données et la détection d'erreurs.
-  **Les adresses de liaison de données** sont également appelées **adresses physiques**:
	-  contenu dans l'en-tête du trame
	- Les adresses de liaison de données sont utilisé UNIQUEMENT pour **la livraison locale de trames de liaison**
	- mise à jour par chaque périphérique qui transfer la trame
	- ex. : L2 header changes for each jump since the MAC address of the source and destination address change
	- ![[Pasted image 20210927025355.png]]
- Trames de LAN et WAN
	- ![[Pasted image 20210927025458.png]]

## Chap 7
### Trames Ethernet 
#### Encapsulation ethernet
- fonctionne au niveau de data link layer et couche physique
- Ethernet est une famille de tech réseau définies par les normes **IEEE 802.2** et **IEEE802.3**
- ![[Pasted image 20210927025845.png]]
- ![[Pasted image 20210927025910.png]]

#### Sous-couche MAC de data link layer
- 2 fonctions:
	- Encapsulation des données IEE802.3:
		- 1 Trame Ethernet
		- 2 Addressage Ehternet
		- 3 Détection des erreurs Ethernet : remorque **FCS (Trame Check Sequence)** pour détection
		- ![[Pasted image 20210927030226.png]]
	- Accès aux supports
		- MAC IEEE 802.3 comprend spécifications sur normes de communication Ethernet sur diff supports ( y compris le cuivre et la fibre optique)
		- ![[Pasted image 20210927030509.png]]


#### Champs de trame Ethernet
- taille minimale **64 octets** et max **1 518 octets**
- ![[Pasted image 20210927030958.png]]
- Le champ préambule n'est pas inclus dans la description de la taille d'une trame.
- Toute trame inférieure à 64 octets est interprétée comme un «fragment de collision» ou une «trame incomplète» et est automatiquement rejetée par les périphériques récepteurs.
	- Les trames de plus de 1 500 octets de données sont considérées comme des trames «jumbo » (géantes) ou « baby giant frames » (légèrement géantes).
- Si la taille d’une trame transmise est inférieure à la taille minimale ou supérieure à la taille
maximale, le périphérique récepteur abandonne la trame. Les trames abandonnées sont
souvent le résultat de collisions ou d’autres signaux rejetés et Ils sont considérés comme
invalides. Les trames Jumbo sont généralement prises en charge par la plupart des
commutateurs et cartes réseau Fast Ethernet et Gigabit Ethernet.

### MAC address et hexa
- Par conséquent, une adresse MAC Ethernet 48 bits peut être exprimée en utilisant
seulement 12 valeurs hexadécimales.
- Sachant qu'un octet (8 bits) est un regroupement binaire courant, la plage binaire de
00000000 à 11111111 correspond, dans le format hexadécimal, à la plage de 00 à FF.
- En hexadécimal, les zéros non significatifs sont toujours affichés pour compléter la
représentation de 8 bits. Par exemple, la valeur binaire 0000 1010 correspond à 0A au
format hexadécimal.
- Les nombres hexadécimaux sont souvent représentés par la valeur précédée de 0x
(par exemple, 0x73) pour distinguer les valeurs décimales et hexadécimales dans la
documentation.
- L'hexadécimal peut également être représenté par un indice 16, ou le nombre
hexadécimal suivi d'un H (par exemple, 73H)

#### MAC Ehternet
- Une adresse MAC Ethernet est une adresse **48 bits** exprimée en 12 chiffres hexadécimaux (or MAC has a lenght of 6 octets bc 1 octet = 8 bits)
- tous les fournisseurs qui vendent des périphériques Ethernet doivent s'inscrire auprès de l'IEEE pour obtenir un code hexadécimal unique à 6 (c'est-à-dire 24 bits ou 3 octets) appelé l'identifiant unique de l'organisation (OUI).
- **Une adresse MAC Ethernet est constituée d'un code OUI de fournisseur hexadécimal à 6, suivi d'une valeur attribuée par le fournisseur hexadécimal à 6**
- ![[Pasted image 20210927031702.png]]
- 

#### Traitement des trames
![[Pasted image 20210927032031.png]]
- Lorsqu'une carte réseau reçoit une trame Ethernet, elle observe l'adresse MAC de destination pour voir si elle correspond à l'adresse MAC physique du périphérique stockée dans la mémoire vive (RAM). En l’absence de correspondance, la carte réseau ignore la trame.
	-  Si elle correspond, la carte réseau transmet la trame aux couches OSI, et la désencapsulation a lieu
- les cartes réseau Ethernet acceptent également les trames si l'adresse MAC de destination est un groupe de diffusion ou de multidiffusion auquel l'hôte appartient.
- ![[Pasted image 20210927032239.png]]
##### Adresse MAC de monodiffusion
- ![[Pasted image 20210927032352.png]]
- L'adresse MAC de monodiffusion est l'adresse unique utilisée lorsqu'une trame est envoyée à partir d'un seul périphérique émetteur, à un seul périphérique destinataire
- Le processus qu'un hôte source utilise pour déterminer l'adresse MAC de destination est appelé protocole **ARP (Address Resolution Protocol)**. Le processus qu'un hôte source utilise pour déterminer l'adresse MAC de destination associée à une adresse IPv6 est connu sous le nom de découverte du voisin (ND).
- ![[Pasted image 20210927032534.png]]


##### Adresse MAC de diffusion
- L'adresse MAC de destination est l'adresse FFFF-
FF-FF-FF-FF au format hexadécimal (48 uns en notation binaire).
- Il est inondé tous les ports de commutateur Ethernet sauf le port entrant. Il n'est pas
transmis par un routeur.
- Si les données encapsulées sont un paquet de diffusion IPv4, cela signifie que le paquet
contient une adresse IPv4 de destination qui a toutes les adresses (1) dans la partie hôte.
Cette numérotation implique que tous les hôtes sur le réseau local (domaine de diffusion)
recevront le paquet et le traiteront
- ![[Pasted image 20210927033316.png]]

##### Adress MAC de multidiffusion
- adresse MAC de destination 01-00-5E pour IPv4 (MAC de destination de 33-33 for IPv6)
- inondé de tous les ports de commutateur Ethernet sauf le port entrant, sauf si le commutateur est configuré pour l'écoute multidiffusion. Il n'est pas transféré par un routeur
- ![[Pasted image 20210927033300.png]]


### Notions sur Commutateur (Switch)
#### Table d'adresse MAC (commutateur Ethernet de couche2)
- lorsqu'un commutateur est activé, la table d'adresse MAC  (aussi appelée table de mémoire associative CAM) est vide
- ![[Pasted image 20210927033537.png]]
#### Transmission et apprentisage du commutateur
- ![[Pasted image 20210927033631.png]]
##### Examiner l'adresse MAC source
- Si l'adresse MAC sourcen'existe pas, elle est ajoutée à la table , tout comme le numéro du port d'entrée. 
	- Si l'adresse MAC source existe, le commutateur réinitialise le compteur d'obsolescence de cette entrée. Par défaut, la plupart des commutateurs Ethernet conservent les entrées dans la table pendant 5 minutes
	- Remarque: si l'adresse MAC source existe dans la table mais sur un port différent, le commutateur la traite comme une nouvelle entrée. L'ancienne entrée est alors remplacée par la même adresse MAC associée au numéro de port actuel.
##### Rechercher adresse MAC de destination (transférer)
- Si addresse de destination est une adresse de monodiffusion, le commutateur recherche une correspondance entre l'adresse MAC de destination de la trame et une entrée dans sa table d'adresses MAC. Si l'adresse MAC de destination se trouve dans la table, le commutateur transfère la trame par le port spécifié.
- Si l'adresse MAC de destination (adresse monodiffusion) ne se trouve pas dans la table, le commutateur transfère la trame sur tous les ports sauf celui d'entrée. Cela s'appelle une monodiffusion inconnue
-  Remarque: si l'adresse MAC de destination est une diffusion ou une multidiffusion, la
trame est également envoyée sur tous les ports à l'exception du port entrant.

![[Pasted image 20210927034059.png]]
![[Pasted image 20210927034108.png]]
![[Pasted image 20210927034137.png]]
![[Pasted image 20210927034150.png]]
![[Pasted image 20210927034202.png]]
![[Pasted image 20210927034445.png]]


### Cable croissé ou directe
- Les connexions entre les appareils nécessitaient une fois l'utilisation d'un câble croisé ou d'un câble direct. Le type de câble requis dépendait du type de dispositifs d'interconnexion.
- Remarque : Une connexion  entre un routeur et un hôte nécessite une connexion croisée. 
	- ![[Pasted image 20210927044856.png]]
- Désormais, la plupart des commutateurs prennent en charge la fonction de commutation automatique d'interface en fonction du support (auto-MDIX). Lorsque vous activez cette fonction, le commutateur détecte le type de câble connecté au port et configure les interfaces en conséquence.

### Summary
- •	Il fonctionne au niveau de la couche liaison de données et de la couche physique. Les normes Ethernet définissent à la fois les protocoles de la couche 2 et les technologies de la couche 1.
•	Ethernet utilise les sous-couches LLC et MAC de la couche de liaison de données pour fonctionner.
•	Les champs de trame Ethernet sont : préambule et délimiteur de trame de départ, adresse MAC de destination, adresse MAC source, EtherType, données et FCS.
•	L'adressage MAC fournit une méthode d'identification des périphériques au couche de liaison de données du modèle OSI.
•	Une adresse MAC Ethernet est une adresse 48 bits exprimée en 12 chiffres hexadécimaux.
•	Lorsqu'un périphérique transfère un message à un réseau Ethernet, l'en-tête Ethernet inclut les adresses MAC source et de destination. Avec Ethernet, des adresses MAC différentes sont utilisées pour la monodiffusion (unicast), la multidiffusion (multicast) et la diffusion
(broadcast) sur la couche 2.
- •	Les décisions d'un commutateur Ethernet de couche 2 du concernant la transmission de données reposent uniquement sur les adresses MAC Ethernet de couche 2.
•	Le commutateur crée la table d'adresses MAC de manière dynamique en examinant l'adresse MAC source des trames reçues sur un port.
•	Pour transmettre les trames, le commutateur recherche une correspondance entre l'adresse MAC de destination qui figure dans la trame et une entrée de la table d'adresses MAC.
•	Les commutateurs utilisent l'une des méthodes suivantes de transmission des données entre des ports réseau: Les deux types de méthodes de commutation Cut-through sont Fast-forward et Fragment-free.
•	Deux méthodes de mise en mémoire tampon sont la mémoire basée sur le port et la mémoire partagée.
•	Deux types de paramètres duplex sont employés pour les communications sur les réseaux Ethernet: le mode semi-duplex et le mode duplex intégral.


---
# [[2021-09-27]]

## Post-test answers

### Débit Vs débit applicatif
-  [[F21 Resaux locaux class notes#trois domaines fonctionnels]]

### Addresses MAC for remote connection
- [[F21 Resaux locaux class notes#Périphériques sur le MËME RÉSEAU😁]]
- [[F21 Resaux locaux class notes#]]

### Difference entre sous-couche MAC et sous-couche LLC 
- [[F21 Resaux locaux class notes#Accès aux données couches réseau 3 network layer et couche liaison de données 2 data link]]
- [[F21 Resaux locaux class notes#Chap 6]]
- for console cable : don't forget to use  **R232**,  choose CONSOLE CABLE
- for straight cable between PC and Swtich: use FastEthernet and use the right ports F0/16 (fast ethernet 0 port 16)
- configure PC 
	- click on it, Desktop, Terminal


238.17.12.11

192.168.14.25 is 11000000.10101000.00001110.00011001


couche MAC: donne addresse MAC et mettre sous forme de drame

topologie physique: locales
topologie logique: addressage et reseau

01-

le client web envoie une demande
HTTP-TCP--IP--EThernet

cable ermet de connecter une laptop au port console: cable console

depanner une prob de connection sur un serveur, les signaux sont deformes sur la carte reseau: couche physique

latence: delai que ca prend pour passer d'un fil a un autre

debit vs debit applicatif:

debit: comprend tous
debit applicatif: enleve la sous-couche qu'on fait


que fait la trame reseau, commutateur lorsque la MAC n'apparait dans le tableau MAC:
	- l'envoie to everyone except source
	
	
	

---
Tags: 

Reference:

Related:
- 