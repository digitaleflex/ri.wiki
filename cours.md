---

# **Introduction aux Réseaux Informatiques**  

## **Module 1 : Qu'est-ce qu'un réseau informatique ?**  

### **1. Définition d’un réseau informatique**  
Un **réseau informatique** est un ensemble d’ordinateurs, de serveurs, de périphériques (imprimantes, caméras, etc.) et d’autres équipements **interconnectés** pour **communiquer et échanger des données**.  

### **2. Pourquoi utilise-t-on un réseau ?**  
- **Partager des ressources** : fichiers, imprimantes, connexion Internet.  
- **Communiquer** : emails, visioconférences, messagerie instantanée.  
- **Travailler à distance** : accès aux fichiers et aux applications depuis n’importe où.  
- **Améliorer la sécurité et la sauvegarde des données**.  

### **3. Les types de réseaux informatiques**  
On distingue plusieurs types de réseaux en fonction de leur taille et de leur portée :  

| Type de réseau | Description |
|---------------|------------|
| **LAN (Local Area Network)** | Réseau local (ex : réseau domestique, réseau d’entreprise). |
| **MAN (Metropolitan Area Network)** | Réseau couvrant une ville (ex : réseau fibre d’un opérateur). |
| **WAN (Wide Area Network)** | Réseau étendu (ex : Internet). |
| **WLAN (Wireless LAN)** | Réseau sans fil basé sur le Wi-Fi. |

### **4. Les composants d’un réseau**  
Un réseau informatique est constitué de plusieurs éléments essentiels :  
- **Les hôtes** : ordinateurs, serveurs, smartphones.  
- **Les équipements d’interconnexion** :  
  - **Switch** : connecte plusieurs appareils dans un réseau local.  
  - **Routeur** : relie plusieurs réseaux (ex : relier un réseau domestique à Internet).  
  - **Point d’accès Wi-Fi** : permet une connexion sans fil.  
- **Les médias de transmission** : câbles Ethernet, fibre optique, ondes radio (Wi-Fi, Bluetooth).  
- **Les protocoles** : règles qui définissent comment les appareils communiquent.  

---

## **Module 2 : Les modèles de communication réseau**  

### **1. Le modèle OSI (Open Systems Interconnection)**  
Le modèle OSI est une **référence théorique** pour comprendre **comment les données circulent** dans un réseau. Il est composé de **7 couches** :  

| N° | Nom de la couche | Rôle |
|----|-----------------|------|
| **7** | Application | Interface utilisateur (ex : navigateur Web, messagerie). |
| **6** | Présentation | Chiffrement, compression, format des données. |
| **5** | Session | Gère l’ouverture et la fermeture des connexions. |
| **4** | Transport | Assure une transmission fiable (TCP/UDP). |
| **3** | Réseau | Gère l’adressage et le routage des paquets (IP). |
| **2** | Liaison de données | Gère les adresses MAC et le transfert de trames (Ethernet). |
| **1** | Physique | Transmission des signaux via câbles, Wi-Fi, fibre optique. |

### **2. Le modèle TCP/IP**  
Le modèle TCP/IP est plus **pratique** et est utilisé sur Internet. Il comporte **4 couches** :  

| Couches OSI | Équivalent TCP/IP | Fonction |
|-------------|------------------|----------|
| Application | **Application** | Services réseau (HTTP, SMTP, FTP). |
| Présentation | **Inclus dans application** | Gestion des formats de données. |
| Session | **Inclus dans application** | Connexion entre applications. |
| Transport | **Transport** | Assure le transport fiable (TCP) ou rapide (UDP). |
| Réseau | **Internet** | Routage des paquets (IP, ICMP). |
| Liaison de données | **Accès réseau** | Transmission physique des données (Ethernet, Wi-Fi). |
| Physique | **Inclus dans accès réseau** | Médias de transmission. |

---

## **Module 3 : Adressage IP et sous-réseaux**  

### **1. L'adresse IP : une identité unique**  
Une adresse IP est une **identification unique** d’un appareil sur un réseau. Il en existe **deux types** :  
- **IPv4** (ex : 192.168.1.1) → 4 nombres entre 0 et 255.  
- **IPv6** (ex : 2001:db8::ff00:42:8329) → utilisé pour remplacer IPv4.  

### **2. Adressage privé et public**  
| Type d'adresse | Description |
|---------------|------------|
| **Adresse privée** | Utilisée dans un réseau local (ex : 192.168.1.10). |
| **Adresse publique** | Attribuée par un FAI pour accéder à Internet. |

### **3. Le masque de sous-réseau**  
Un **masque de sous-réseau** (ex : 255.255.255.0) détermine **quelle partie** de l’adresse IP appartient au réseau et quelle partie identifie l’hôte.  

Exemple :  
- **192.168.1.10 / 255.255.255.0**  
- Ici, **192.168.1** est la partie réseau et **.10** est l’hôte.  

---

## **Module 4 : Les protocoles réseau**  

| Protocole | Fonction |
|-----------|----------|
| **HTTP / HTTPS** | Navigation Web. |
| **FTP** | Transfert de fichiers. |
| **SMTP / IMAP / POP3** | Envoi et réception d’e-mails. |
| **DNS** | Convertit les noms de domaine en adresses IP. |
| **DHCP** | Attribue dynamiquement des adresses IP. |
| **ICMP** | Utilisé pour le diagnostic réseau (ping). |

---

## **Module 5 : Sécurité et dépannage réseau**  

### **1. Protéger un réseau**  
- **Utiliser un pare-feu** : bloque les connexions non autorisées.  
- **Sécuriser le Wi-Fi** : WPA2/WPA3, mot de passe fort.  
- **Utiliser un VPN** : crypte les communications sur Internet.  

### **2. Outils de dépannage**  
- `ping` : Vérifie si une machine répond.  
- `tracert` (Windows) / `traceroute` (Linux) : Affiche le chemin des paquets.  
- `nslookup` : Résout un nom de domaine en IP.  
- `ipconfig` (Windows) / `ifconfig` (Linux) : Affiche la configuration réseau.  

---

## **Conclusion**  
Ce cours t’a donné une **base solide** sur les réseaux informatiques. On a vu :  
✔ Ce qu’est un réseau et pourquoi il est utile.  
✔ Les types de réseaux (LAN, WAN, etc.).  
✔ Les modèles OSI et TCP/IP.  
✔ L’adressage IP et les sous-réseaux.  
✔ Les protocoles réseau essentiels.  
✔ Les bases de la sécurité et du dépannage.  

**Prochaines étapes :**  
- Approfondir les notions de **routage et switching**.  
- Découvrir le **pentesting et la cybersécurité réseau**.  
- Tester des commandes réseau en **ligne de commande**.  

---
