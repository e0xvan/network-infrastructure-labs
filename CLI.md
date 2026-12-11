# Configuration CLI — Lab Multi-Sites

## Sommaire
- Setup commun (routeurs et switches)
- Switchs L2 : configuration VLANs et liens trunks
- Switch L3 : configuration SVI et routage
- Routeurs : configuration WAN et RIPv2
 - DHCP et helper-address

## Setup commun aux appareils (Switch L2, L3 et Routeur)

```
[HOSTNAME]>en
[HOSTNAME]#conf t
[HOSTNAME](config)#no ip domain-lookup
[HOSTNAME](config)#enable password [SITE]123
[HOSTNAME](config)#service password-encryption
[HOSTNAME](config)#banner motd # 
------------------------------
[SITE] (ETAGE) : ACCES RESERVE
------------------------------
# 
[HOSTNAME](config)#ex
[HOSTNAME]#write memory
```

# Configuration VLANs sur les Switchs du siège de l'entreprise
## HQ-E1-SW1
### Configuration VLAN 10 — POSTES sur les ports FastEthernet0/1-4

```
[HOSTNAME](config)#interface range FastEthernet0/1-4
[HOSTNAME](config-if)#switchport mode access
[HOSTNAME](config-if)#interface#switchport access vlan 10
```

### Configuration VLAN 20 — SERVEUR sur le port GigabitEthernet0/2

```
[HOSTNAME](config)#interface range FastEthernet0/5
[HOSTNAME](config-if)#switchport mode access
[HOSTNAME](config-if)#interface#switchport access vlan 20
```
