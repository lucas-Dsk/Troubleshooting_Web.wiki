# Troubleshooting Mail 1

- **Auteur(s)** : Desbeek Lucas
- **Date** : 15/12/2025
- **Usage des IAGs** : mise en forme uniquement.

---

# 1. Bug Report
- Retour du client : Les employés savent consulter leurs emails via mutt, mais n'arrivent pas à en envoyer. 

- Le bug est reproductible en utilisant la simulation GNS3 fournie. Pour cela :

   - Démarrer le logiciel GNS3 la VM fournie, en s'assurant que cette dernière dispose d'une connectivité Internet.
   - Démarrer les deux postes clients et les deux serveurs.
   - Sur le serveur DHCP : lancer la commande "dhcpd -d" dans le répertoire /etc/dhcp/.
   - Sur le résolveur DNS : lancer la commande "named -g" dans le répertoire /etc/bind/.
   - Sur le serveur mail : postfix start et dovecot 

<img width="1274" height="1020" alt="image" src="https://github.com/user-attachments/assets/0ad42d33-4ad4-4162-b207-599d41bf70b4" />

- Pour mettre en évidence le bug, ouvrir une console sur le poste "direction" et simuler une navigation Web via un "ping [www.google.com](http://www.google.com/)" : Le ping échoue.

<img width="607" height="79" alt="image" src="https://github.com/user-attachments/assets/175aa861-9bb3-4e13-bad6-81d4a7983289" />

---

# 2. Collecte des symptômes

Pour les symptômes, nous allons procéder couche par couche : Couche réseau, couche transport puis couche applicative.

### Connectivité réseau
Pour vérifier la connectivité Internet, on effectue un ping vers un hôte distant.

=> Résultat attendu : reponse de la machine 8.8.8.8 

=> Résultat obtenu : La machine distante (IP 8.8.8.8) a bien répondu aux sondes Ping 

<img width="751" height="266" alt="image" src="https://github.com/user-attachments/assets/5d293352-a008-4d56-bb6a-99d23195c015" />

Conclusion : le poste du directeur dispose d'une connectivité IP valide
### Couche Transport
- On vérifie que le serveur DNS est bien à l'écoute sur le port 53 avec netstat : 
<img width="972" height="333" alt="image" src="https://github.com/user-attachments/assets/4453f679-f74f-4e55-85b1-d9192d7c502b" />
On constate que le port 53 est bien à l'écoute en TCP et en UDP donc le problème ne vient de là.


### Couche Applicative 
Comme nous soupçonnons que notre problème vient du DNS, nous allons vérifier la couche applicative : 

- Nous allons analyser les trames Wireshark pour essayer d'identifier le problème: 
<img width="1132" height="172" alt="image" src="https://github.com/user-attachments/assets/a5e3eb33-0ae2-44ed-8470-f6aa43d11d84" />

Nous pouvons constater que le DNS arrive bien à trouver l'adresse de www.google.com mais que qu'il n'arrive pas à localiser le woodytoys.lab.

Nous pouvons donc en déduire qu'il y a une erreur au moment de renvoyer l'info au réseau ayant effectuer la requête.

# 3.identification du problème
Allons maintenant voir dans le fichier de configuration:
<img width="778" height="296" alt="image" src="https://github.com/user-attachments/assets/9ea1abad-2d7c-4f65-b842-58c744dec872" />

Nous constatons que l'adresse du réseaux indiquer dans le allow-recursion est la mauvaise Adresse. Elle n'est pas censé être 192.168.1.0/24 mais 192.168.0.0/24. L'erreur vient donc de là : le réseaux en question n'a juste pas le droit d'interroger le resolveur.


# 4. Proposition de solution
Le problème peut être régler très rapidement. Il suffit de modifier l'adresse incorrect pas l'adresse du réseaux ( 192.168.1.0 en 192.168.0.0):
<img width="527" height="296" alt="image" src="https://github.com/user-attachments/assets/217a10d6-7f58-444c-ab5d-33d35b4ef8e0" />

Vérifions maintenant si le problème est résolu après avoir redémarrer le résolveur bien évidement : 
<img width="823" height="241" alt="image" src="https://github.com/user-attachments/assets/8f259611-355d-4e46-b8ca-30dfc295ed2a" />

Nous pouvons constater que le ping vers www.google.com passe et que les utilisateurs vont pouvoir à nouveau naviguer sur Internet.
