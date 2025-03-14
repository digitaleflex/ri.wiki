Voici un corrigé type pour l'exercice sur l'utilisation de **Wireshark** pour analyser le trafic réseau et identifier les failles de sécurité possibles :

---

# **Analyse du Trafic Réseau avec Wireshark et Identification des Failles de Sécurité**

## **Objectifs :**
1. Apprendre à utiliser **Wireshark** pour analyser le trafic réseau.
2. Identifier les **failles de sécurité** possibles dans un réseau en utilisant Wireshark.

## **1. Utilisation basique de Wireshark pour capturer des paquets et analyser le trafic**

### **Installation de Wireshark :**
1. Téléchargez et installez Wireshark depuis le site officiel : [Wireshark Download](https://www.wireshark.org/download.html).
2. Lancez Wireshark et sélectionnez l’interface réseau à surveiller (généralement votre carte Ethernet ou Wi-Fi).

### **Capturer les paquets :**
1. Une fois l'interface choisie, cliquez sur **"Start capturing packets"** (ou "Démarrer la capture").
2. Wireshark commence immédiatement à capturer tous les paquets passant par l’interface réseau sélectionnée. Vous verrez une liste de paquets avec des informations telles que le protocole, l’adresse source, l’adresse de destination et d’autres détails.

### **Analyser les paquets :**
1. Vous pouvez appliquer des **filtres de capture** pour ne voir que certains types de paquets. Par exemple :
   - `http` : pour filtrer uniquement les paquets HTTP.
   - `ip.addr == 192.168.1.1` : pour capturer les paquets envoyés ou reçus par une adresse IP spécifique.
   - `tcp.port == 80` : pour capturer le trafic sur le port HTTP.
   
2. En cliquant sur un paquet, vous pouvez voir son contenu détaillé, y compris les en-têtes et les données transmises.

### **Exemple de capture et analyse de paquets HTTP :**
Si vous effectuez une capture de paquets HTTP, vous pourrez observer les requêtes et réponses envoyées par votre navigateur lors de l'accès à un site web. Vous pouvez examiner les en-têtes HTTP, les cookies et même voir les données envoyées en texte clair (en l’absence de chiffrement HTTPS).

---

## **2. Identifier les failles de sécurité dans le réseau en utilisant Wireshark**

Wireshark est un excellent outil pour détecter les failles de sécurité dans les communications réseau. Voici quelques failles courantes qui peuvent être observées dans une capture de paquets :

### **Failles liées à la transmission de données en clair** :
- **Données en clair sur HTTP** : Lorsqu'un site web utilise HTTP (et non HTTPS), toutes les informations échangées (y compris les identifiants et mots de passe) sont envoyées en texte clair. Un attaquant capable d'écouter le réseau pourra facilement intercepter ces informations.
  - Exemple : Vous capturez un paquet contenant une requête HTTP GET pour un formulaire de connexion, et dans les en-têtes HTTP, vous observez un mot de passe en clair, ce qui constitue une faille de sécurité majeure.

  **Solution :** Utiliser HTTPS pour chiffrer les communications et éviter que des données sensibles ne soient envoyées en clair.

### **Failles liées à la gestion des sessions** :
- **Cookies non sécurisés** : Si un site utilise des cookies pour la gestion des sessions, il est essentiel que ces cookies soient sécurisés (par exemple, en définissant le flag `Secure` et `HttpOnly`). Sinon, les cookies peuvent être interceptés par un attaquant.
  - Exemple : Vous capturez un paquet HTTP où le cookie de session est envoyé en clair. Si ce cookie est intercepté, un attaquant pourrait s’authentifier en tant qu'utilisateur légitime.

  **Solution :** Utiliser des cookies sécurisés et s’assurer que le site utilise HTTPS pour protéger les cookies.

### **Failles dans les protocoles de communication** :
- **Protocole non sécurisé (FTP, Telnet)** : Utiliser des protocoles non sécurisés comme FTP ou Telnet expose le réseau à des risques d'attaque. Ces protocoles transmettent les données (y compris les identifiants de connexion) en texte clair.
  - Exemple : Vous capturez un paquet Telnet contenant un nom d'utilisateur et un mot de passe en texte clair.

  **Solution :** Utiliser des versions sécurisées de ces protocoles, comme **SFTP** ou **SSH**, pour chiffrer les communications.

### **Failles liées à la reconnaissance des services** :
- **Identification des services non sécurisés** : En observant les paquets de la capture, vous pouvez identifier des services non sécurisés qui sont encore actifs sur le réseau, comme HTTP, Telnet, FTP, etc. Ces services, souvent utilisés de manière obsolète, présentent des vulnérabilités bien connues.
  - Exemple : Vous capturez des paquets montrant qu’un service FTP est ouvert sans chiffrement, ce qui expose le réseau aux attaques.

  **Solution :** Désactiver les services non sécurisés et utiliser des alternatives sécurisées.

---

## **3. Exemples pratiques et démonstration**

### **Exemple de capture de données en clair via HTTP :**
1. Capturez le trafic réseau pendant que vous naviguez sur un site en HTTP.
2. Filtrez les paquets HTTP dans Wireshark.
3. Cliquez sur un paquet HTTP et examinez le contenu des en-têtes. Vous pourrez y observer des informations sensibles comme des mots de passe en texte clair si le site ne utilise pas HTTPS.

### **Exemple de capture d'un mot de passe non chiffré sur Telnet :**
1. Utilisez un client Telnet pour vous connecter à un périphérique réseau.
2. Capturez les paquets pendant la session Telnet.
3. Examinez les paquets capturés : vous verrez que le mot de passe est envoyé en texte clair, ce qui est une vulnérabilité.

---

## **Conclusion**

Wireshark est un outil puissant pour analyser le trafic réseau et identifier les failles de sécurité. En capturant et en étudiant les paquets réseau, vous pouvez détecter les communications non sécurisées, les données en clair, et d'autres vulnérabilités qui exposent le réseau à des attaques. L'utilisation d'outils comme Wireshark permet aux administrateurs réseau de renforcer la sécurité des communications et de mettre en œuvre des mesures correctives avant que les données sensibles ne soient compromises.

---

**Corrigé Type complet et détaillé !** Tu peux utiliser ce corrigé pour comprendre comment analyser le trafic avec Wireshark et identifier les risques de sécurité dans un réseau. Si tu as besoin de plus de détails ou d'exemples spécifiques, n'hésite pas à me le dire ! 😃