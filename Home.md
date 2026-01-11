# Troubleshooting Web 1

- **Auteur(s)** : Desbeek Lucas
- **Date** : 11/01/2025
- **Usage des IAGs** : mise en forme uniquement.

---

# 1. Bug Report
- Retour du client : Le serveur gère deux sites : le site www.woodytoys.lab et le site blog.woodytoys.lab.  Actuellement, l'adresse blog.woodytoys.lab    
  affiche le site web principal au lieu du blog lui-même!

- Le bug est reproductible en utilisant la simulation GNS3 fournie. Pour cela :

   - Commencez par démarrer votre machine virtuelle de Labo GNS3. 
   - Télécharger le fichier GNS3 correspondant à chaque exercice depuis la machine hôte.
   - Copier-coller le fichier sur le bureau de votre machine virtuelle. (Le drag & drop devrait fonctionner. Si pas, configurer VMWare afin que cela soit
     faisable). Alternative : Récupérez le fichier sur Moodle depuis la VM elle-même. 
   - Une fois le projet disponible sur le bureau de la machine virtuelle, double-cliquez dessus pour lancer GNS3.
   - Lancez l'ensemble des machines grâce au bouton démarrer (petit triangle vert).
   - Assurez-vous que les serveurs DHCP, SOA et DNS sont bien démarrés. 
   - Pour réparer les répertoires éventuellement perturbés par le portage du labo, vous pouvez utiliser le script "repair-config.sh" disponible dans le
     répertoire /etc/apache2. 
   - Démarrer ensuite Apache et commencez votre troubleshooting.  
<img width="565" height="47" alt="image" src="https://github.com/user-attachments/assets/cb8a8c01-c977-4d8f-ab2a-99e076850f1b" />

- Pour mettre en évidence le bug, ouvrir une console sur le poste "atelier" ou "direction" et entrer les commandes links http://blog.woodytoys.lab
et links http://www.woodytoys.lab. Nous constatons que le le blog.woodytoys.lab renvoie egalement sur la page par default qui est www.woodytoys.lab.
<img width="1292" height="666" alt="image" src="https://github.com/user-attachments/assets/13dd2c40-caba-402c-90ab-b59d17a5b413" />---

# 2. Collecte des symptômes

Pour les symptômes, nous allons procéder couche par couche : Couche réseau, couche transport puis couche applicative.

### Couche réseau et Transport 
Pour vérifier la connectivité Internet, on effectue un ping vers un hôte distant.

=> Résultat attendu : reponse de la machine www.woodytoys.lab

=> Résultat obtenu : La machine distante (www.woodytoys.lab) a bien répondu aux sondes Ping 

<img width="875" height="217" alt="image" src="https://github.com/user-attachments/assets/9092d708-b4e9-4bf4-8315-b71e4aa4416d" />

=> Résultat attendu : reponse de la machine blog.woodytoys.lab

=> Résultat obtenu : La machine distante (blog.woodytoys.lab) a bien répondu aux sondes Ping 

<img width="792" height="215" alt="image" src="https://github.com/user-attachments/assets/be0215a9-ff36-4225-b842-9391775633f6" />


Conclusion : Avec ces commandes on vérifie que la couche réseau ainsi que la couche transport fonctionne correctement. Dans ce cas les deux sont opérationnels et fonctionne sans aucun soucis 

### Couche Transport
- 
<img width="747" height="241" alt="image" src="https://github.com/user-attachments/assets/359e7bb1-dc07-410e-a6bf-a53b7ac49d74" />
> 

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

<img width="703" height="283" alt="image" src="https://github.com/user-attachments/assets/58a24687-ff8c-4a9c-8a38-436b20365995" />

<img width="992" height="310" alt="image" src="https://github.com/user-attachments/assets/79b06dca-f107-4501-97f3-f3c793b1dca0" />

