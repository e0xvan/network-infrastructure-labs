# Configuration CLI — Lab Multi-Sites (Siège HQ)

## Sommaire
- Setup commun (routeurs et switches)
- Switchs L2 : configuration VLANs et liens trunks
- Switch L3 : configuration SVI et routage
- Routeurs : configuration WAN et RIPv2
- DHCP et helper-address

---

## Setup commun aux appareils (Switch L2, L3 et Routeur)

```cisco CLI
[HOSTNAME]>enable
[HOSTNAME]#configure terminal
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

# Configuration VLANs et liens trunks sur les Switchs du siège de l'entreprise

## HQ-E1-SW1 (Premier étage du siège)

### Configuration VLANs globale

```cisco CLI
HQ-E1-SW1>enable
HQ-E1-SW1#configure terminal
HQ-E1-SW1(config)#vlan 10
HQ-E1-SW1(config-vlan)#name POSTES
HQ-E1-SW1(config-vlan)#vlan 20
HQ-E1-SW1(config-vlan)#name SERVEURS
HQ-E1-SW1(config-vlan)#vlan 30
HQ-E1-SW1(config-vlan)#name PERIPHERIQUES
HQ-E1-SW1(config-vlan)#exit
```

### Configuration VLAN 10 — POSTES sur les ports FastEthernet0/1-4

```cisco CLI
HQ-E1-SW1(config)#interface range FastEthernet0/1 - 4
HQ-E1-SW1(config-if-range)#switchport mode access
HQ-E1-SW1(config-if-range)#switchport access vlan 10
HQ-E1-SW1(config-if-range)#exit
```

### Configuration VLAN 20 — SERVEUR sur le port GigabitEthernet0/2

```cisco CLI
HQ-E1-SW1(config)#interface GigabitEthernet0/2
HQ-E1-SW1(config-if)#switchport mode access
HQ-E1-SW1(config-if)#switchport access vlan 20
HQ-E1-SW1(config-if)#exit
```

### Configuration du lien trunk entre le Switch L2 du premier étage et le L3

```cisco
HQ-E1-SW1(config)#interface GigabitEthernet0/1
HQ-E1-SW1(config-if)#switchport mode trunk
HQ-E1-SW1(config-if)#switchport trunk allowed vlan 10,20,30
HQ-E1-SW1(config-if)#exit
HQ-E1-SW1(config)#exit
HQ-E1-SW1#write memory
```

---

## HQ-E2-SW1 (Deuxième étage du siège)

### Configuration VLANs globale

```cisco CLI
HQ-E2-SW1>enable
HQ-E2-SW1#configure terminal
HQ-E2-SW1(config)#vlan 10
HQ-E2-SW1(config-vlan)#name POSTES
HQ-E2-SW1(config-vlan)#vlan 20
HQ-E2-SW1(config-vlan)#name SERVEURS
HQ-E2-SW1(config-vlan)#vlan 30
HQ-E2-SW1(config-vlan)#name PERIPHERIQUES
HQ-E2-SW1(config-vlan)#exit
```

### Configuration VLAN 10 — Postes sur les ports FastEthernet0/1-3

```cisco CLI
HQ-E2-SW1(config)#interface range FastEthernet0/1 - 3
HQ-E2-SW1(config-if-range)#switchport mode access
HQ-E2-SW1(config-if-range)#switchport access vlan 10
HQ-E2-SW1(config-if-range)#exit
```

### Configuration VLAN 30 — PERIPHERIQUES sur les ports FastEthernet0/4-5

```cisco CLI
HQ-E2-SW1(config)#interface range FastEthernet0/4 - 5
HQ-E2-SW1(config-if-range)#switchport mode access
HQ-E2-SW1(config-if-range)#switchport access vlan 30
HQ-E2-SW1(config-if-range)#exit
```

### Configuration du lien trunk entre le Switch L2 du deuxième étage et le L3 sur l'interface GigabitEthernet0/2

```cisco CLI
HQ-E2-SW1(config)#interface GigabitEthernet0/2
HQ-E2-SW1(config-if)#switchport mode trunk
HQ-E2-SW1(config-if)#switchport trunk allowed vlan 10,20,30
HQ-E2-SW1(config-if)#exit
HQ-E2-SW1(config)#exit
HQ-E2-SW1#write memory
```

---

# Configuration VLANs, liens trunks, SVI et routage du Switch L3

## HQ-MLSW1

### Configuration VLANs globale et activation du routage

```cisco CLI
HQ-MLSW1>enable
HQ-MLSW1#configure terminal
HQ-MLSW1(config)#ip routing
HQ-MLSW1(config)#vlan 10
HQ-MLSW1(config-vlan)#name POSTES
HQ-MLSW1(config-vlan)#vlan 20
HQ-MLSW1(config-vlan)#name SERVEURS
HQ-MLSW1(config-vlan)#vlan 30
HQ-MLSW1(config-vlan)#name PERIPHERIQUES
HQ-MLSW1(config-vlan)#exit
```

### Configuration liens trunk vers les Switchs des deux étages sur les ports GigabitEthernet1/0/1-2

```cisco CLI
HQ-MLSW1(config)#interface range GigabitEthernet1/0/1 - 2
HQ-MLSW1(config-if-range)#switchport mode trunk
HQ-MLSW1(config-if-range)#switchport trunk allowed vlan 10,20,30
HQ-MLSW1(config-if-range)#exit
```

### Configuration des SVIs et du relais DHCP (`ip helper-address`) sur le Switch de niveau 3

```cisco CLI
HQ-MLSW1(config)#interface Vlan10
HQ-MLSW1(config-if)#ip address 192.168.10.254 255.255.255.0
HQ-MLSW1(config-if)#ip helper-address 192.168.20.200
HQ-MLSW1(config-if)#no shutdown
HQ-MLSW1(config-if)#interface Vlan20
HQ-MLSW1(config-if)#ip address 192.168.20.254 255.255.255.0
HQ-MLSW1(config-if)#ip helper-address 192.168.20.200
HQ-MLSW1(config-if)#no shutdown
HQ-MLSW1(config-if)#interface Vlan30
HQ-MLSW1(config-if)#ip address 192.168.30.254 255.255.255.0
HQ-MLSW1(config-if)#ip helper-address 192.168.20.200
HQ-MLSW1(config-if)#no shutdown
HQ-MLSW1(config-if)#exit
```

### Configuration du lien routé `/30` vers le Routeur de sortie du siège sur le port GigabitEthernet1/0/24
 
```cisco CLI
HQ-MLSW1(config)#interface GigabitEthernet1/0/24
HQ-MLSW1(config-if)#no switchport
HQ-MLSW1(config-if)#ip address 10.0.1.1 255.255.255.252
HQ-MLSW1(config-if)#no shutdown
HQ-MLSW1(config-if)#exit
```

### Configuration RIPv2 sur HQ-MLSW1

```cisco CLI
HQ-MLSW1(config)#router rip
HQ-MLSW1(config-router)#version 2
HQ-MLSW1(config-router)#no auto-summary
HQ-MLSW1(config-router)#network 192.168.10.0
HQ-MLSW1(config-router)#network 192.168.20.0
HQ-MLSW1(config-router)#network 192.168.30.0
HQ-MLSW1(config-router)#network 10.0.1.0
HQ-MLSW1(config-router)#exit
HQ-MLSW1(config)#exit
HQ-MLSW1#write memory
```

---

# Configuration du Routeur de l'entreprise

## HQ-R1

### Configuration de base complète de HQ-R1

```cisco CLI
HQ-R1>enable
HQ-R1#conf t
HQ-R1(config)#hostname HQ-R1
HQ-R1(config)#no ip domain-lookup
HQ-R1(config)#enable password HQ123
HQ-R1(config)#service password-encryption
HQ-R1(config)#banner motd ^C
------------------------------
HQ-R1 : ACCES RESERVE
------------------------------
^C
HQ-R1(config)#interface GigabitEthernet0/0
HQ-R1(config-if)#ip address 10.0.1.2 255.255.255.252
HQ-R1(config-if)#no sh
HQ-R1(config-if)#exit
HQ-R1(config)#exit
HQ-R1#write mem
```

### Configuration de l'interface reliant au Switch L3 sur le port GigabitEthernet0/0

```cisco CLI
HQ-R1>enable
HQ-R1#conf t
HQ-R1(config)#interface GigabitEthernet0/0
HQ-R1(config-if)#ip address 10.0.1.2 255.255.255.252
HQ-R1(config-if)#no sh
HQ-R1(config-if)#exit
HQ-R1(config)#exit
HQ-R1#write mem
```
