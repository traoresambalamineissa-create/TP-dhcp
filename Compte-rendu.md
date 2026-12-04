# COMPTE RENDU DE TRAVAUX PRATIQUES

## TP : Mise en place des VLAN 802.1Q et DHCP sous Ubuntu 24.04

### 1. Présentation du TP

Ce travail pratique porte sur la mise en place d'une infrastructure réseau utilisant la technologie VLAN 802.1Q et le service DHCP sous Ubuntu Server 24.04.

### 2. Objectifs du TP

Les objectifs principaux sont :

- Comprendre le fonctionnement des VLAN.
- Mettre en œuvre le protocole 802.1Q.
- Configurer un environnement réseau avec Open vSwitch.
- Mettre en place un service DHCP.
- Tester la communication entre les différentes machines virtuelles.

### 3. Environnement de travail

Les outils utilisés sont :

- Ubuntu Server 24.04
- KVM / QEMU
- Virt-Manager
- Open vSwitch (OVS)
- Libvirt
- Terminal Linux

### 4. Architecture réseau

L'infrastructure repose sur une configuration réseau permettant de gérer plusieurs VLAN.

Les VLAN utilisés dans le laboratoire sont :

- VLAN 10
- VLAN 20
- VLAN 30

Le commutateur virtuel Open vSwitch permet de gérer le trafic entre les différents réseaux virtuels.

### 5. Étapes de réalisation

#### 5.1 Installation de l'environnement

Installation et préparation d'Ubuntu Server 24.04 ainsi que des outils nécessaires à la virtualisation.

#### 5.2 Configuration des VLAN

Mise en place des VLAN 10, 20 et 30 avec le protocole 802.1Q.

#### 5.3 Configuration du DHCP

Préparation du service DHCP afin de permettre l'attribution automatique des adresses IP aux machines clientes.

#### 5.4 Tests et vérifications

Réalisation des tests permettant de vérifier le fonctionnement de la configuration réseau.

### 6. Difficultés rencontrées

Cette partie présente les difficultés rencontrées pendant la réalisation du TP et les solutions apportées.

### 7. Résultats obtenus

Présenter ici les résultats des configurations et des tests effectués.

### 8. Conclusion

Ce TP m'a permis de renforcer mes connaissances en administration réseau, en virtualisation et en segmentation des réseaux grâce aux VLAN 802.1Q.

Il m'a également permis de mettre en pratique plusieurs notions étudiées en télécommunications et réseaux.
