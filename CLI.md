# Configuration CLI : Lab Multi-Sites (Siège HQ & Agence Lyon)

## Sommaire
- Setup commun (routeurs et switches)
- Site 1 : Siège HQ (`HQ-E1-SW1`, `HQ-E2-SW1`, `HQ-E1-MLSW`, `HQ`)
- Site 2 : Agence Lyon (`AG_LYO-E1-SW1`, `AG_LYO-E2-SW1`, `AG_LYO-E1-MLSW`, `AG-LYO`)
- Plan d'adressage & DHCP centralisé (`HQ-E1-DHCP`)

---

## Setup commun aux appareils (Switch L2, L3 et Routeur)

```cisco
[HOSTNAME]>enable
[HOSTNAME]#configure terminal
[HOSTNAME](config)#hostname [HOSTNAME]
[HOSTNAME](config)#no ip domain-lookup
[HOSTNAME](config)#enable password [SITE]123
[HOSTNAME](config)#service password-encryption
[HOSTNAME](config)#banner motd ^C
------------------------------
[SITE] (ETAGE) : ACCES RESERVE
------------------------------
^C
[HOSTNAME](config)#exit
[HOSTNAME]#write memory
```

# SITE 1 : SIÈGE (HQ)

## HQ-E1-SW1 (Premier étage du siège)

### Configuration de base

```cisco
Switch>enable
Switch#configure terminal
Switch(config)#hostname HQ-E1-SW1
HQ-E1-SW1(config)#no ip domain-lookup
HQ-E1-SW1(config)#enable password HQ123
HQ-E1-SW1(config)#service password-encryption
HQ-E1-SW1(config)#banner motd ^C
--------------------------
HQ ETAGE 1 : ACCES RESERVE
--------------------------
^C
HQ-E1-SW1(config)#exit
HQ-E1-SW1#write memory
```

### Configuration VLANs globale

```cisco
HQ-E1-SW1>enable
HQ-E1-SW1#configure terminal
HQ-E1-SW1(config)#vlan 10
HQ-E1-SW1(config-vlan)#name POSTES
HQ-E1-SW1(config-vlan)#vlan 20
HQ-E1-SW1(config-vlan)#name SERVEURS
HQ-E1-SW1(config-vlan)#vlan 30
HQ-E1-SW1(config-vlan)#name PERIPHERIQUES
HQ-E1-SW1(config-vlan)#exit
HQ-E1-SW1(config)#exit
HQ-E1-SW1#write memory
```

### Configuration VLAN 10 (POSTES) sur les ports FastEthernet0/1-4

```cisco
HQ-E1-SW1>enable
HQ-E1-SW1#configure terminal
HQ-E1-SW1(config)#interface range FastEthernet0/1 - 4
HQ-E1-SW1(config-if-range)#switchport mode access
HQ-E1-SW1(config-if-range)#switchport access vlan 10
HQ-E1-SW1(config-if-range)#exit
HQ-E1-SW1(config)#exit
HQ-E1-SW1#write memory
```

### Configuration VLAN 20 (SERVEURS) sur le port GigabitEthernet0/2

```cisco
HQ-E1-SW1>enable
HQ-E1-SW1#configure terminal
HQ-E1-SW1(config)#interface GigabitEthernet0/2
HQ-E1-SW1(config-if)#switchport mode access
HQ-E1-SW1(config-if)#switchport access vlan 20
HQ-E1-SW1(config-if)#exit
HQ-E1-SW1(config)#exit
HQ-E1-SW1#write memory
```

### Configuration du lien trunk vers `HQ-E1-MLSW` sur GigabitEthernet0/1

```cisco
HQ-E1-SW1>enable
HQ-E1-SW1#configure terminal
HQ-E1-SW1(config)#interface GigabitEthernet0/1
HQ-E1-SW1(config-if)#switchport mode trunk
HQ-E1-SW1(config-if)#switchport trunk allowed vlan 10,20,30
HQ-E1-SW1(config-if)#exit
HQ-E1-SW1(config)#exit
HQ-E1-SW1#write memory
```

## HQ-E2-SW1 (Deuxième étage du siège)

### Configuration de base

```cisco
Switch>enable
Switch#configure terminal
Switch(config)#hostname HQ-E2-SW1
HQ-E2-SW1(config)#no ip domain-lookup
HQ-E2-SW1(config)#enable password HQ123
HQ-E2-SW1(config)#service password-encryption
HQ-E2-SW1(config)#banner motd ^C
--------------------------
HQ ETAGE 2 : ACCES RESERVE
--------------------------
^C
HQ-E2-SW1(config)#exit
HQ-E2-SW1#write memory
```

### Configuration VLANs globale

```cisco
HQ-E2-SW1>enable
HQ-E2-SW1#configure terminal
HQ-E2-SW1(config)#vlan 10
HQ-E2-SW1(config-vlan)#name POSTES
HQ-E2-SW1(config-vlan)#vlan 20
HQ-E2-SW1(config-vlan)#name SERVEURS
HQ-E2-SW1(config-vlan)#vlan 30
HQ-E2-SW1(config-vlan)#name PERIPHERIQUES
HQ-E2-SW1(config-vlan)#exit
HQ-E2-SW1(config)#exit
HQ-E2-SW1#write memory
```

### Configuration VLAN 10 (POSTES) sur les ports FastEthernet0/1-3

```cisco
HQ-E2-SW1>enable
HQ-E2-SW1#configure terminal
HQ-E2-SW1(config)#interface range FastEthernet0/1 - 3
HQ-E2-SW1(config-if-range)#switchport mode access
HQ-E2-SW1(config-if-range)#switchport access vlan 10
HQ-E2-SW1(config-if-range)#exit
HQ-E2-SW1(config)#exit
HQ-E2-SW1#write memory
```

### Configuration VLAN 20 (SERVEURS) sur le port GigabitEthernet0/1

```cisco
HQ-E2-SW1>enable
HQ-E2-SW1#configure terminal
HQ-E2-SW1(config)#interface GigabitEthernet0/1
HQ-E2-SW1(config-if)#switchport mode access
HQ-E2-SW1(config-if)#switchport access vlan 20
HQ-E2-SW1(config-if)#exit
HQ-E2-SW1(config)#exit
HQ-E2-SW1#write memory
```

### Configuration VLAN 30 (PERIPHERIQUES) sur les ports FastEthernet0/4-5

```cisco
HQ-E2-SW1>enable
HQ-E2-SW1#configure terminal
HQ-E2-SW1(config)#interface range FastEthernet0/4 - 5
HQ-E2-SW1(config-if-range)#switchport mode access
HQ-E2-SW1(config-if-range)#switchport access vlan 30
HQ-E2-SW1(config-if-range)#exit
HQ-E2-SW1(config)#exit
HQ-E2-SW1#write memory
```

### Configuration du lien trunk vers `HQ-E1-MLSW` sur GigabitEthernet0/2

```cisco
HQ-E2-SW1>enable
HQ-E2-SW1#configure terminal
HQ-E2-SW1(config)#interface GigabitEthernet0/2
HQ-E2-SW1(config-if)#switchport mode trunk
HQ-E2-SW1(config-if)#switchport trunk allowed vlan 10,20,30
HQ-E2-SW1(config-if)#exit
HQ-E2-SW1(config)#exit
HQ-E2-SW1#write memory
```

## HQ-E1-MLSW (Premier étage du siège)

### Configuration de base

```cisco
Switch>enable
Switch#configure terminal
Switch(config)#hostname HQ-E1-MLSW
HQ-E1-MLSW(config)#no ip domain-lookup
HQ-E1-MLSW(config)#enable password HQ123
HQ-E1-MLSW(config)#service password-encryption
HQ-E1-MLSW(config)#banner motd ^C
------------------
HQ : ACCES RESERVE
------------------
^C
HQ-E1-MLSW(config)#exit
HQ-E1-MLSW#write memory
```

### Configuration VLANs globale et activation du routage

```cisco
HQ-E1-MLSW>enable
HQ-E1-MLSW#configure terminal
HQ-E1-MLSW(config)#ip routing
HQ-E1-MLSW(config)#vlan 10
HQ-E1-MLSW(config-vlan)#name POSTES
HQ-E1-MLSW(config-vlan)#vlan 20
HQ-E1-MLSW(config-vlan)#name SERVEURS
HQ-E1-MLSW(config-vlan)#vlan 30
HQ-E1-MLSW(config-vlan)#name PERIPHERIQUES
HQ-E1-MLSW(config-vlan)#exit
HQ-E1-MLSW(config)#exit
HQ-E1-MLSW#write memory
```

### Configuration liens trunk vers les Switchs des deux étages sur GigabitEthernet1/0/1-2

```cisco
HQ-E1-MLSW>enable
HQ-E1-MLSW#configure terminal
HQ-E1-MLSW(config)#interface range GigabitEthernet1/0/1 - 2
HQ-E1-MLSW(config-if-range)#switchport mode trunk
HQ-E1-MLSW(config-if-range)#switchport trunk allowed vlan 10,20,30
HQ-E1-MLSW(config-if-range)#exit
HQ-E1-MLSW(config)#exit
HQ-E1-MLSW#write memory
```

### Configuration des SVIs et du relais DHCP

```cisco
HQ-E1-MLSW>enable
HQ-E1-MLSW#configure terminal
HQ-E1-MLSW(config)#interface Vlan10
HQ-E1-MLSW(config-if)#ip address 192.168.10.254 255.255.255.0
HQ-E1-MLSW(config-if)#ip helper-address 192.168.20.200
HQ-E1-MLSW(config-if)#no shutdown
HQ-E1-MLSW(config-if)#interface Vlan20
HQ-E1-MLSW(config-if)#ip address 192.168.20.254 255.255.255.0
HQ-E1-MLSW(config-if)#ip helper-address 192.168.20.200
HQ-E1-MLSW(config-if)#no shutdown
HQ-E1-MLSW(config-if)#interface Vlan30
HQ-E1-MLSW(config-if)#ip address 192.168.30.254 255.255.255.0
HQ-E1-MLSW(config-if)#ip helper-address 192.168.20.200
HQ-E1-MLSW(config-if)#no shutdown
HQ-E1-MLSW(config-if)#exit
HQ-E1-MLSW(config)#exit
HQ-E1-MLSW#write memory
```

### Configuration du lien routé vers le Routeur `HQ` sur GigabitEthernet1/0/24

```cisco
HQ-E1-MLSW>enable
HQ-E1-MLSW#configure terminal
HQ-E1-MLSW(config)#interface GigabitEthernet1/0/24
HQ-E1-MLSW(config-if)#no switchport
HQ-E1-MLSW(config-if)#ip address 10.0.1.1 255.255.255.252
HQ-E1-MLSW(config-if)#no shutdown
HQ-E1-MLSW(config-if)#exit
HQ-E1-MLSW(config)#exit
HQ-E1-MLSW#write memory
```

### Configuration RIPv2 sur `HQ-E1-MLSW`

```cisco
HQ-E1-MLSW>enable
HQ-E1-MLSW#configure terminal
HQ-E1-MLSW(config)#router rip
HQ-E1-MLSW(config-router)#version 2
HQ-E1-MLSW(config-router)#no auto-summary
HQ-E1-MLSW(config-router)#network 192.168.10.0
HQ-E1-MLSW(config-router)#network 192.168.20.0
HQ-E1-MLSW(config-router)#network 192.168.30.0
HQ-E1-MLSW(config-router)#network 10.0.1.0
HQ-E1-MLSW(config-router)#exit
HQ-E1-MLSW(config)#exit
HQ-E1-MLSW#write memory
```

## HQ (Routeur de sortie du siège)

### Configuration de base

```cisco
Router>enable
Router#configure terminal
Router(config)#hostname HQ
HQ(config)#no ip domain-lookup
HQ(config)#enable password HQ123
HQ(config)#service password-encryption
HQ(config)#banner motd ^C
------------------
HQ : ACCES RESERVE
------------------
^C
HQ(config)#exit
HQ#write memory
```

### Configuration des interfaces LAN (`Gig0/0`) et WAN (`Gig0/1`)

```cisco
HQ>enable
HQ#configure terminal
HQ(config)#interface GigabitEthernet0/0
HQ(config-if)#ip address 10.0.1.2 255.255.255.252
HQ(config-if)#no shutdown
HQ(config-if)#exit
HQ(config)#interface GigabitEthernet0/1
HQ(config-if)#ip address 172.16.0.1 255.255.255.252
HQ(config-if)#no shutdown
HQ(config-if)#exit
HQ(config)#exit
HQ#write memory
```

### Configuration RIPv2 sur `HQ`

```cisco
HQ>enable
HQ#configure terminal
HQ(config)#router rip
HQ(config-router)#version 2
HQ(config-router)#no auto-summary
HQ(config-router)#network 10.0.1.0
HQ(config-router)#network 172.16.0.0
HQ(config-router)#network 192.168.10.0
HQ(config-router)#network 192.168.20.0
HQ(config-router)#network 192.168.30.0
HQ(config-router)#exit
HQ(config)#exit
HQ#write memory
```

---

# SITE 2 : AGENCE LYON (`AG-LYO`)

## AG_LYO-E1-SW1 (Premier étage de Lyon)

### Configuration de base

```cisco
Switch>enable
Switch#configure terminal
Switch(config)#hostname AG_LYO-E1-SW1
AG_LYO-E1-SW1(config)#no ip domain-lookup
AG_LYO-E1-SW1(config)#enable password LYO123
AG_LYO-E1-SW1(config)#service password-encryption
AG_LYO-E1-SW1(config)#banner motd ^C
-----------------------
AG LYON : ACCES RESERVE
-----------------------
^C
AG_LYO-E1-SW1(config)#exit
AG_LYO-E1-SW1#write memory
```

### Configuration VLANs globale

```cisco
AG_LYO-E1-SW1>enable
AG_LYO-E1-SW1#configure terminal
AG_LYO-E1-SW1(config)#vlan 10
AG_LYO-E1-SW1(config-vlan)#name POSTES
AG_LYO-E1-SW1(config-vlan)#vlan 20
AG_LYO-E1-SW1(config-vlan)#name SERVEURS
AG_LYO-E1-SW1(config-vlan)#vlan 30
AG_LYO-E1-SW1(config-vlan)#name PERIPHERIQUES
AG_LYO-E1-SW1(config-vlan)#exit
AG_LYO-E1-SW1(config)#exit
AG_LYO-E1-SW1#write memory
```

### Configuration VLAN 10 (POSTES) sur les ports FastEthernet0/1-3

```cisco
AG_LYO-E1-SW1>enable
AG_LYO-E1-SW1#configure terminal
AG_LYO-E1-SW1(config)#interface range FastEthernet0/1 - 3
AG_LYO-E1-SW1(config-if-range)#switchport mode access
AG_LYO-E1-SW1(config-if-range)#switchport access vlan 10
AG_LYO-E1-SW1(config-if-range)#exit
AG_LYO-E1-SW1(config)#exit
AG_LYO-E1-SW1#write memory
```

### Configuration VLAN 30 (PÉRIPHÉRIQUES) sur le port FastEthernet0/4

```cisco
AG_LYO-E1-SW1>enable
AG_LYO-E1-SW1#configure terminal
AG_LYO-E1-SW1(config)#interface FastEthernet0/4
AG_LYO-E1-SW1(config-if)#switchport mode access
AG_LYO-E1-SW1(config-if)#switchport access vlan 30
AG_LYO-E1-SW1(config-if)#exit
AG_LYO-E1-SW1(config)#exit
AG_LYO-E1-SW1#write memory
```

### Configuration du lien trunk vers `AG_LYO-E1-MLSW` sur GigabitEthernet0/1

```cisco
AG_LYO-E1-SW1>enable
AG_LYO-E1-SW1#configure terminal
AG_LYO-E1-SW1(config)#interface GigabitEthernet0/1
AG_LYO-E1-SW1(config-if)#switchport mode trunk
AG_LYO-E1-SW1(config-if)#switchport trunk allowed vlan 10,20,30
AG_LYO-E1-SW1(config-if)#exit
AG_LYO-E1-SW1(config)#exit
AG_LYO-E1-SW1#write memory
```

---

## AG_LYO-E2-SW1 (Deuxième étage de Lyon)

### Configuration de base

```cisco
Switch>enable
Switch#configure terminal
Switch(config)#hostname AG_LYO-E2-SW1
AG_LYO-E2-SW1(config)#no ip domain-lookup
AG_LYO-E2-SW1(config)#enable password LYO123
AG_LYO-E2-SW1(config)#service password-encryption
AG_LYO-E2-SW1(config)#banner motd ^C
-----------------------
AG LYON : ACCES RESERVE
-----------------------
^C
AG_LYO-E2-SW1(config)#exit
AG_LYO-E2-SW1#write memory
```

### Configuration VLANs globale

```cisco
AG_LYO-E2-SW1>enable
AG_LYO-E2-SW1#configure terminal
AG_LYO-E2-SW1(config)#vlan 10
AG_LYO-E2-SW1(config-vlan)#name POSTES
AG_LYO-E2-SW1(config-vlan)#vlan 20
AG_LYO-E2-SW1(config-vlan)#name SERVEURS
AG_LYO-E2-SW1(config-vlan)#vlan 30
AG_LYO-E2-SW1(config-vlan)#name PERIPHERIQUES
AG_LYO-E2-SW1(config-vlan)#exit
AG_LYO-E2-SW1(config)#exit
AG_LYO-E2-SW1#write memory
```

### Configuration VLAN 10 (POSTES) sur les ports FastEthernet0/1-3

```cisco
AG_LYO-E2-SW1>enable
AG_LYO-E2-SW1#configure terminal
AG_LYO-E2-SW1(config)#interface range FastEthernet0/1 - 3
AG_LYO-E2-SW1(config-if-range)#switchport mode access
AG_LYO-E2-SW1(config-if-range)#switchport access vlan 10
AG_LYO-E2-SW1(config-if-range)#exit
AG_LYO-E2-SW1(config)#exit
AG_LYO-E2-SW1#write memory
```

### Configuration du lien trunk vers `AG_LYO-E1-MLSW` sur GigabitEthernet0/2

```cisco
AG_LYO-E2-SW1>enable
AG_LYO-E2-SW1#configure terminal
AG_LYO-E2-SW1(config)#interface GigabitEthernet0/2
AG_LYO-E2-SW1(config-if)#switchport mode trunk
AG_LYO-E2-SW1(config-if)#switchport trunk allowed vlan 10,20,30
AG_LYO-E2-SW1(config-if)#exit
AG_LYO-E2-SW1(config)#exit
AG_LYO-E2-SW1#write memory
```

---

## AG_LYO-E1-MLSW (Premier étage de Lyon)

### Configuration de base

```cisco
Switch>enable
Switch#configure terminal
Switch(config)#hostname AG_LYO-E1-MLSW
AG_LYO-E1-MLSW(config)#no ip domain-lookup
AG_LYO-E1-MLSW(config)#enable password LYO123
AG_LYO-E1-MLSW(config)#service password-encryption
AG_LYO-E1-MLSW(config)#banner motd ^C
-----------------------
AG LYON : ACCES RESERVE
-----------------------
^C
AG_LYO-E1-MLSW(config)#exit
AG_LYO-E1-MLSW#write memory
```

### Configuration VLANs globale et activation du routage

```cisco
AG_LYO-E1-MLSW>enable
AG_LYO-E1-MLSW#configure terminal
AG_LYO-E1-MLSW(config)#ip routing
AG_LYO-E1-MLSW(config)#vlan 10
AG_LYO-E1-MLSW(config-vlan)#name POSTES
AG_LYO-E1-MLSW(config-vlan)#vlan 20
AG_LYO-E1-MLSW(config-vlan)#name SERVEURS
AG_LYO-E1-MLSW(config-vlan)#vlan 30
AG_LYO-E1-MLSW(config-vlan)#name PERIPHERIQUES
AG_LYO-E1-MLSW(config-vlan)#exit
AG_LYO-E1-MLSW(config)#exit
AG_LYO-E1-MLSW#write memory
```

### Configuration liens trunk vers les Switchs des deux étages sur GigabitEthernet1/0/1-2

```cisco
AG_LYO-E1-MLSW>enable
AG_LYO-E1-MLSW#configure terminal
AG_LYO-E1-MLSW(config)#interface range GigabitEthernet1/0/1 - 2
AG_LYO-E1-MLSW(config-if-range)#switchport mode trunk
AG_LYO-E1-MLSW(config-if-range)#switchport trunk allowed vlan 10,20,30
AG_LYO-E1-MLSW(config-if-range)#exit
AG_LYO-E1-MLSW(config)#exit
AG_LYO-E1-MLSW#write memory
```

### Configuration des SVIs et du relais DHCP vers `HQ-E1-DHCP` (`192.168.20.200`)

```cisco
AG_LYO-E1-MLSW>enable
AG_LYO-E1-MLSW#configure terminal
AG_LYO-E1-MLSW(config)#interface Vlan10
AG_LYO-E1-MLSW(config-if)#ip address 192.168.40.254 255.255.255.0
AG_LYO-E1-MLSW(config-if)#ip helper-address 192.168.20.200
AG_LYO-E1-MLSW(config-if)#no shutdown
AG_LYO-E1-MLSW(config-if)#interface Vlan30
AG_LYO-E1-MLSW(config-if)#ip address 192.168.50.254 255.255.255.0
AG_LYO-E1-MLSW(config-if)#ip helper-address 192.168.20.200
AG_LYO-E1-MLSW(config-if)#no shutdown
AG_LYO-E1-MLSW(config-if)#exit
AG_LYO-E1-MLSW(config)#exit
AG_LYO-E1-MLSW#write memory
```

### Configuration du lien routé vers le Routeur `AG-LYO` sur GigabitEthernet1/0/24

```cisco
AG_LYO-E1-MLSW>enable
AG_LYO-E1-MLSW#configure terminal
AG_LYO-E1-MLSW(config)#interface GigabitEthernet1/0/24
AG_LYO-E1-MLSW(config-if)#no switchport
AG_LYO-E1-MLSW(config-if)#ip address 10.0.2.1 255.255.255.252
AG_LYO-E1-MLSW(config-if)#no shutdown
AG_LYO-E1-MLSW(config-if)#exit
AG_LYO-E1-MLSW(config)#exit
AG_LYO-E1-MLSW#write memory
```

### Configuration RIPv2 sur `AG_LYO-E1-MLSW`

```cisco
AG_LYO-E1-MLSW>enable
AG_LYO-E1-MLSW#configure terminal
AG_LYO-E1-MLSW(config)#router rip
AG_LYO-E1-MLSW(config-router)#version 2
AG_LYO-E1-MLSW(config-router)#no auto-summary
AG_LYO-E1-MLSW(config-router)#network 192.168.40.0
AG_LYO-E1-MLSW(config-router)#network 192.168.50.0
AG_LYO-E1-MLSW(config-router)#network 10.0.2.0
AG_LYO-E1-MLSW(config-router)#exit
AG_LYO-E1-MLSW(config)#exit
AG_LYO-E1-MLSW#write memory
```

## AG-LYO (Routeur de sortie de Lyon)

### Configuration de base

```cisco
Router>enable
Router#configure terminal
Router(config)#hostname AG-LYO
AG-LYO(config)#no ip domain-lookup
AG-LYO(config)#enable password LYO123
AG-LYO(config)#service password-encryption
AG-LYO(config)#banner motd ^C
----------------------
AG-LYO : ACCES RESERVE
----------------------
^C
AG-LYO(config)#exit
AG-LYO#write memory
```

### Configuration des interfaces LAN (`Gig0/0`) et WAN (`Gig0/1`)

```cisco
AG-LYO>enable
AG-LYO#configure terminal
AG-LYO(config)#interface GigabitEthernet0/0
AG-LYO(config-if)#ip address 10.0.2.2 255.255.255.252
AG-LYO(config-if)#no shutdown
AG-LYO(config-if)#exit
AG-LYO(config)#interface GigabitEthernet0/1
AG-LYO(config-if)#ip address 172.16.0.2 255.255.255.252
AG-LYO(config-if)#no shutdown
AG-LYO(config-if)#exit
AG-LYO(config)#exit
AG-LYO#write memory
```

### Configuration RIPv2 sur `AG-LYO`

```cisco
AG-LYO>enable
AG-LYO#configure terminal
AG-LYO(config)#router rip
AG-LYO(config-router)#version 2
AG-LYO(config-router)#no auto-summary
AG-LYO(config-router)#network 10.0.2.0
AG-LYO(config-router)#network 172.16.0.0
AG-LYO(config-router)#network 192.168.40.0
AG-LYO(config-router)#network 192.168.50.0
AG-LYO(config-router)#exit
AG-LYO(config)#exit
AG-LYO#write memory
```

# Plan d'adressage & DHCP centralisé (`HQ-E1-DHCP`)

* **Serveur DHCP (`HQ-E1-DHCP`)** : `192.168.20.200` / `255.255.255.0` — Passerelle `192.168.20.254`
* **Pools DHCP configurés** :
  * `HQ` — VLAN 10 (`POSTES`) : `192.168.10.0/24` | GW `192.168.10.254` | DNS `8.8.8.8`
  * `HQ` — VLAN 20 (`SERVEURS`) : `192.168.20.0/24` | GW `192.168.20.254` | DNS `8.8.8.8`
  * `HQ` — VLAN 30 (`PERIPHERIQUES`) : `192.168.30.0/24` | GW `192.168.30.254` | DNS `8.8.8.8`
  * `LYO` — VLAN 10 (`POSTES`) : `192.168.40.0/24` | GW `192.168.40.254` | DNS `8.8.8.8`
  * `LYO` — VLAN 30 (`PERIPHERIQUES`) : `192.168.50.0/24` | GW `192.168.50.254` | DNS `8.8.8.8` (ou IP statique `192.168.50.x` sur les imprimantes)
