Welcome to the serveur-debian8-ovh wiki!

## Étape numéro 1 
### Première connexion et création d'un utilisateur : 

1. Se connecter en SSH sur son serveur VPS en root => $ **`ssh root@vps000000.ovh.net`**
1. Mettre à jour le serveur en faisant => $ **`apt-get update et apt-get upgrade`**
1. Créer un utilisateur => # **`adduser toto`**
1. Ajouter l'utilisateur au groupe sudo => $ **`gpasswd -a toto sudo`**
1. Générer sa clé SSH (si pas encore fait)
1. Se déconnecter du serveur => $ "**`exit`** + entrée" ou "**`ctrl + c`**"
1. Copier sa clé publique SSH dans le dossier de l'utilisateur sur le VPS => $ **`ssh-copy-id toto@vps000000.ovh.net`**
1. Se connecter en SSH sur le VPS avec l'utilisateur toto (sans mot de passe) => $ **`ssh toto@vps000000.ovh.net`**
1. Sécuriser son fichier en réservant tous les droits du fichier **authorized_keys** à l'utilisateur toto => $ **`chmod 600 .ssh/authorized_keys`**


## Étape numéro 2 
### Installation de la dernière version stable Nginx : 

1. Installer curl si ce n'est pas déjà fait => # **`sudo apt-get install curl`**
1. Install Nginx => # **`sudo apt-get install nginx`**
1. Mettre à jour les les listes apt => # **`sudo apt-get update`**
1. Lancer Nginx => # **`sudo service nginx start`**
1. En cas d'erreur qui dit "`Failed to start nginx.service: Unit nginx.service is masked.`" Tapez cette commande pour corriger le problème puis relancer Nginx => $ **`sudo systemctl unmask nginx`**
1. Pour être sur que Nginx se relancer automatiquement au reboot serveur => $ **`sudo update-rc.d nginx defaults`**
1. Se rendre sur l'adresse de son VPS via un navigateur pour vérifier que Nginx fonctionne correctement =>  **`http://vps000000.ovh.net`**  

![](https://framapic.org/Ob8QUcZjLp70/UxS8fwNr3lRj)


## Étape numéro 3 
### Installation du serveur MySQL :

1. Mettre à jour les sources.list => $ **`sudo apt-get update`**
1. Installer le serveur MySQL => $ **`sudo apt-get install mysql-server`**  

![](https://framapic.org/2pm1qqrPfkY4/yFBthTosla3H)  

1. Entrer le mot de passe root pour le serveur MySQL
1. Sécuriser son installation MySQL => $ **`mysql_secure_installation`**
1. Entrez votre mot de passe root choisi à l'étape installation
1. Répondre non au changement de mot de passe root (sauf si vous voulez le changer)
1. Répondre oui aux questions suivantes


## Étape numéro 4 
### Installation de PHP5-fpm :

1. Installer PHP 5 => $ **`sudo apt-get install php5 php5-fpm php5-mysql`**
1. Pour que PHP fonctionne correctement avec Nginx, nous allons renommer le fichier default => $ **`sudo mv /etc/nginx/sites-available/default /etc/nginx/sites-available/default.old`**
1. Nous allons recréer un nouveau fichier default de base qui gère bien PHP => $ **`sudo nano /etc/nginx/sites-available/default`**
1. Nous allons coller le code de base suivant =>  https://gist.github.com/HachemiH/32b0b04471dff2392c85
1. Remplacer **`your_site_name.com`** par **`vps000000.ovh.net`**
1. Sauvegarder et quitter
1. Nous allons créer un fichier phpinfo pour tester si Nginx et Php-fpm s'entendent bien => $ **`sudo nano /usr/share/nginx/html/info.php`**
1. Coller le petit code php dedans =>  **`<?php phpinfo(); ?>`**
1. On redémarre le service Nginx => $ **`sudo service nginx restart`**
1. On redémarre le service PHP5-fpm => $ **`sudo service php5-fpm restart`**
1. Il n'y a plus qu'à se rendre sur l'url du phpinfo de votre VPS => **`http://vps000000.ovh.net/info.php`**
1. Vous devriez obtenir une page comme la capture d'écran ci-dessous :   

![](https://framapic.org/rnYZ3uIZTTCP/flLFdvgKrTBs)


## Étape numéro 5 
### Configuration du VHost Nginx :

1. En étant connecté à toto, se rendre sur son dossier home => $ **`cd + entrée`**
1. Créer un dossier www dans lequel nous allons stocker notre site web => $ **`mkdir www`**
1. Créer un fichier index.html pour avoir une page personnalisée => $ **`nano www/index.html`**
1. ajouter un peu de code HTML de son choix dans l'index
1. Création du fichier host pour le domaine toto.fr => $ **`sudo nano /etc/nginx/sites-available/toto.fr`**
1. Coller le contenu du fichier toto.fr => # https://gist.github.com/HachemiH/6cfe11f2b9f4d4e7b18d
1. Activation du site toto.fr dans Nginx en créant un lien symbolique => $ **`sudo ln -s /etc/nginx/sites-available/toto.fr /etc/nginx/sites-enabled/`**
1. Pour éviter quelques erreurs nous allons éditer le fichier nginx.conf => $ **`sudo nano /etc/nginx/nginx.conf`**
1. En première ligne du fichier nginx.conf si l'user est défini à nginx, remplacer l'user pour www-data => $ **`user www-data;`**
1. Dé-commenter la ligne en enlevant le "#" devant => # **`server_tokens off;`**
1. Dé-commenter la ligne en enlevant le "#" devant => # **`server_names_hash_bucket_size 64;`**
1. Nous allons pouvoir redémarrer Nginx => $ **`sudo service nginx restart`**


## Étape numéro 6 
### Configuration de DNS sur l'interface OVH :

1. Dans la catégorie "Domaines" de OVH, cliquez sur votre nom de domaine.`**
1. Dans "Zone DNS" trouvez le type "A".`**
1. Le modifier et remplacer la cible par votre adresse IPv4 (Disponible dans l'email d'OVH par exemple.)`**
1. Le changement peut prendre plusieurs heures /!\`**

## Étape numéro 7
### Certifications SSL :

1. On met à jour avec un **`sudo apt-get update`**
1. On installe git pour récupérer la certification : **`sudo apt-get install git bc`**
1. On clone le contenu distant chez nous : **`sudo git clone https://github.com/letsencrypt/letsencrypt /opt/letsencrypt`**
1. On désactive nginx pour utiliser le port 80 : **`sudo service nginx stop`**
1. On vérifie l'inactivité sur le port 80 : $ **`netstat -na | grep ':80.*LISTEN' `** Si il n'y a rien c'est que le port 80 est libre
1. $ **`cd /opt/letsencrypt`**
1. $ **`./letsencrypt-auto certonly --standalone`**
1. Entrer votre adresse e-mail, accepter la license, puis rentrer votre nom de domaine sous la forme toto.fr www.toto.fr
1. Changer la config par le fichier donné (En sudo!) dans /etc/nginx/sites-available/toto.fr 
1. Se rendre dans /opt/letsencrypt et générer la clef $ **`sudo openssl dhparam -out dhparam.pem 4096`**
1. Revenez dans votre dossier personnel avec un **`cd`**
1. Puis démarrez Nginx  **`sudo service nginx restart`**
1. Tester votre site sur navigateur, puis rentrez l'URL dans https://www.ssllabs.com/ssltest/ afin de le tester.

## Étape numéro 8
### tranferer ces fichier via ftp, installation d'un serveur ftp:
1. Traditionnelle mise à jour: ** sudo apt-get update ** puis **sudo apt-get upgrade**
1. Installer le serveur: ** sudo apt-get instal vsftpd **
1. Configurer le server: **sudo nano /etc/vsftpd.conf**
1. Inserer la configuration par default  => # https://gist.github.com/GuillaumeM59/774c200cfb20e38a3a3e
1. Création 