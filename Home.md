# Troubleshooting Web 2

- **Auteur(s)** : Desbeek Lucas
- **Date** : 12/01/2025
- **Usage des IAGs** : mise en forme/orthographe 

---

# 1. Bug Report
- Retour du client : Le site http://www.woodytoys.lab refuse de s'afficher.  Par contre, la page d'accueil est bel et bien accessible via http://www.woodytoys.lab/index.html.  Le blog, quant à lui, ne semble pas touché par la même bizarrerie.  

- Le bug est reproductible en utilisant la simulation GNS3 fournie. Pour cela :

   - Commencez par démarrer votre machine virtuelle. 
   - Télécharger le fichier GNS3 correspondant à la simulation d'organisation de l'entreprise.
   - Copier-coller le fichier sur le bureau de votre machine virtuelle. (Le drag & drop devrait fonctionner. Si pas, configurer VMWare afin que cela soit
     faisable). 
   - Une fois le projet disponible sur le bureau de la machine virtuelle, double-cliquez dessus pour lancer GNS3.
   - Lancez l'ensemble des machines grâce au bouton démarrer (petit triangle vert).
   - Assurez-vous que les serveurs DHCP, SOA et DNS sont bien démarrés. 
   - Pour réparer les répertoires éventuellement perturbés par le portage du labo, vous pouvez utiliser le script "repair-config.sh" disponible dans le
     répertoire /etc/apache2. 
   - Démarrer ensuite Apache.
  
<img width="565" height="47" alt="image" src="https://github.com/user-attachments/assets/cb8a8c01-c977-4d8f-ab2a-99e076850f1b" />

### Schéma de l'entreprise :  

<img width="651" height="487" alt="image" src="https://github.com/user-attachments/assets/b6aab97f-c74c-4d45-b156-8a01e3f6e7da" />


- Pour mettre en évidence le bug, ouvrir une console sur le poste "atelier" ou "direction" et entrer la commande links http://www.woodytoys.lab. Nous constatons que le Post Directeur ne parviens pas à trouver la page www.woodytoys.lab.

<img width="1505" height="552" alt="image" src="https://github.com/user-attachments/assets/b9917aab-c51f-4391-8e7d-3f3c49f61dc7" />

 Mais qu'il affiche cependant la page sans problème en écrivant cette commande : links http://www.woodytoys.lab/index.html.

<img width="1505" height="707" alt="image" src="https://github.com/user-attachments/assets/b7c85dae-3ab6-49ca-a720-ef28a98de160" />



# 2. Collecte des symptômes

Grâce aux premières observations menées ci-dessus nous pouvons déjà avoir quelques théories sur le bug à corriger. En effet cela pourrais être soit un problème de nom renseigner dans le Virtual Host ou alors une erreur de chemin menant jusqu'au site en question. 

Pour vérifier cela analysons les trames WireShark :

<img width="1188" height="433" alt="image" src="https://github.com/user-attachments/assets/715c6c49-86fc-42d8-b122-801522a28e9a" />

Nous pouvons voir qu'à la trame 7 le serveur nous renvoie une erreur 404 (NOT FOUND). Nous allons donc maintenant vérifier tout les points qui pourrait causer cette erreur.

Tout d'abord vérifions si le serveur écoute sur le/les bon(s) port(s) pour cela utilisons netstat -tulpn et apache2ctl -S : 

<img width="782" height="133" alt="image" src="https://github.com/user-attachments/assets/7ebb9363-5294-41b3-8531-40119ea21ea3" />
<img width="810" height="426" alt="image" src="https://github.com/user-attachments/assets/a8e46073-a6ba-47a8-a890-7c774be0592d" />

Nous pouvons voir que le serveur écoute sur le port 80 qui est comme nous pouvons le voir avec la commande apache2ctl -S est bien le port des Virtuals Hosts.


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

