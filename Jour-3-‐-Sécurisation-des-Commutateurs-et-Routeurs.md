# 🔐 **Sécurisation des Commutateurs et Routeurs**  

## 1. **Meilleures Pratiques de Sécurité pour un Commutateur et un Routeur**  

### 🔹 **Utilisation de Mots de Passe Forts**  
Un mot de passe fort est essentiel pour empêcher l'accès non autorisé aux dispositifs réseau. Un mot de passe sécurisé devrait comporter une combinaison de lettres majuscules et minuscules, de chiffres et de caractères spéciaux, et être d'une longueur minimale de 12 caractères. Il est également recommandé de changer les mots de passe par défaut des appareils réseau, car ils sont souvent bien connus des attaquants.

### 🔹 **Filtrage des Adresses MAC**  
Le filtrage des adresses MAC permet de restreindre l'accès aux dispositifs autorisés dans le réseau. En activant cette fonctionnalité, seuls les périphériques dont l'adresse MAC est inscrite dans la liste blanche peuvent se connecter au réseau. Cela ajoute une couche supplémentaire de sécurité pour prévenir les connexions non autorisées.

### 🔹 **Désactivation des Ports Inutilisés**  
Les ports inutilisés doivent être désactivés pour éviter toute tentative d'accès via ces points non protégés. Cela réduit les risques de sécurité associés aux vulnérabilités des ports ouverts. Les ports qui ne sont pas utilisés pour des connexions réseau spécifiques doivent être fermés ou administrativement désactivés.

### 🔹 **Activation du Protocole SSH**  
Le protocole SSH (Secure Shell) est une méthode sécurisée pour accéder à distance à un routeur ou un commutateur. Contrairement à Telnet, qui transmet les données en texte clair, SSH chiffre les communications, offrant ainsi une sécurité accrue. L'activation de SSH permet de sécuriser l'administration des dispositifs réseau.

### 🔹 **Segmentation avec des VLANs**  
La segmentation du réseau avec des VLANs permet de diviser un grand réseau en sous-réseaux plus petits et mieux protégés. Cette segmentation limite la propagation des attaques, car un attaquant qui compromet un VLAN n’a pas accès à l'ensemble du réseau.

---

## 2. **Configuration de Sécurité sur un Routeur ou un Commutateur Cisco**  

Voici un exemple de configuration de sécurité basique sur un commutateur ou routeur Cisco.

### 🔹 **Changer le Mot de Passe**  
1. Se connecter au périphérique via la console ou SSH.  
2. Passer en mode privilégié :  
   ```bash
   enable
   ```
3. Configurer un mot de passe pour l’accès privilégié :
   ```bash
   configure terminal
   enable secret MonMotDePasseFort
   ```
4. Configurer le mot de passe pour la ligne console et vty (accès distant) :
   ```bash
   line con 0
   password MonMotDePasseConsole
   login
   exit
   line vty 0 4
   password MonMotDePasseVTY
   login
   exit
   ```

### 🔹 **Activer SSH au lieu de Telnet**  
1. Générer une clé RSA pour activer SSH :
   ```bash
   configure terminal
   ip domain-name monsite.local
   crypto key generate rsa
   ```
2. Activer SSH et désactiver Telnet :
   ```bash
   line vty 0 4
   transport input ssh
   exit
   ```

### 🔹 **Désactivation des Ports Inutilisés**  
1. Désactiver les interfaces inutilisées :
   ```bash
   configure terminal
   interface range fa0/3 - 24
   shutdown
   ```

### 🔹 **Filtrage des Adresses MAC**  
1. Activer le filtrage des adresses MAC sur une interface :
   ```bash
   configure terminal
   interface fa0/1
   switchport port-security
   switchport port-security mac-address sticky
   ```

### 🔹 **Restreindre les Connexions via ACLs**  
1. Créer une liste de contrôle d'accès (ACL) pour autoriser ou bloquer des adresses IP spécifiques :
   ```bash
   configure terminal
   ip access-list standard ACL1
   permit 192.168.1.0 0.0.0.255
   deny any
   exit
   interface fa0/1
   ip access-group ACL1 in
   ```

---

## 3. **Exemple de Sécurisation d'un Routeur Cisco**  
Voici un résumé des étapes clés pour sécuriser un routeur Cisco :

1. **Changer les mots de passe par défaut** et définir des mots de passe forts pour les accès privilégiés, les lignes console et les accès distants.  
2. **Activer SSH** pour l’administration sécurisée.  
3. **Désactiver les ports inutilisés** et fermer les interfaces non utilisées pour empêcher les accès non autorisés.  
4. **Activer le filtrage des adresses MAC** pour restreindre l’accès réseau aux dispositifs autorisés.  
5. **Configurer des ACLs** pour restreindre l’accès aux ressources réseau critiques.  
6. **Activer le VLAN pour la segmentation du réseau** et l’isolation des flux de données sensibles.

---

## Conclusion  
Pour assurer la sécurité des commutateurs et routeurs dans un réseau, il est essentiel de mettre en œuvre des pratiques solides de configuration. En utilisant des mots de passe sécurisés, en filtrant les adresses MAC, en désactivant les ports inutilisés et en activant SSH pour les connexions distantes, on peut grandement réduire le risque d'attaques. La configuration de VLANs et de ACLs permet de segmenter et de contrôler l'accès au réseau de manière plus efficace.
