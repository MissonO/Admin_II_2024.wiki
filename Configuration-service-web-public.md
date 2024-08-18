# Mise en place du serveur web et des services associés

## Liens vers les sites : 

* [Web](https://www.l1-20.ephec-ti.be/)
* [Blog](https://blog.l1-20.ephec-ti.be/)

## Vidéo de présentation 

<details><summary>Vidéo</summary>
<br>

[demoDns.webm](https://github.com/user-attachments/assets/9eb0ee52-66e4-45c8-aa4c-5d9331af0d70)

</details>
### Travail dans un dossier /web dédié
Pour organiser les fichiers et configurations liés au serveur web, travaillez dans un répertoire dédié appelé /web. Ce répertoire contiendra les configurations Nginx, les fichiers HTML, ainsi que tout autre fichier nécessaire pour la gestion du serveur web.

### Lancement d'un conteneur Nginx classique
La commande suivante démarre un conteneur Docker exécutant Nginx, un serveur web performant. Le port 80 du conteneur (HTTP) est mappé au port 80 de l'hôte, permettant d'accéder au site web via l'adresse IP du VPS.

`docker run --name web -d -p 80:80 nginx`

### Configuration de base pour un site web
Le fichier de configuration Nginx ci-dessous définit un site web statique qui écoute sur le port 80 et utilise www.l1-20.ephec-ti.be comme nom de domaine. Les fichiers HTML du site sont servis depuis le répertoire /var/www/html/www/ dans le conteneur.

```
events {
}

http {
    server {
        listen          80;
        server_name     www.l1-20.ephec-ti.be;
        index           index.html;
        root            /var/www/html/www/;
    }
}
```

### Modification pour le virtual host
Pour gérer plusieurs sites web sur le même serveur Nginx, vous devez configurer des virtual hosts. Dans cet exemple, un second site web est ajouté sous le nom de domaine blog.l1-20.ephec-ti.be, avec ses fichiers HTML situés dans /var/www/html/blog/. Cela permet de servir plusieurs sites depuis le même conteneur Nginx.
```
  GNU nano 7.2                                                            nginx.conf
events {
}

http {
    server {
        listen          80;
        server_name     www.l1-20.ephec-ti.be;
        index           index.html;
        root            /var/www/html/www/;
    }
    server {
        listen          80;
        server_name     blog.l1-20.ephec-ti.be;
        index           index.html;
        root            /var/www/html/blog/;
    }
}
```

### Lancement du conteneur avec l'image personnalisée
Une fois le fichier de configuration Nginx modifié pour inclure les virtual hosts, vous pouvez créer une image Docker personnalisée et lancer le conteneur. Le répertoire local contenant les fichiers HTML est monté sur le répertoire /var/www/html/ du conteneur, ce qui permet de gérer facilement les fichiers du site web. 
` docker run -d -p 80:80 --name web --mount type=bind,source=$(pwd)/html,target=/var/www/html/ nginx_perso`

<details><summary>Verification du fonctionnement du site web</summary>
<br>

![image](https://github.com/user-attachments/assets/9011afec-be04-47f5-a9e4-8ec47f50e302)

Après avoir démarré le conteneur, il est essentiel de vérifier que le site web est correctement servi par Nginx. Cela peut être fait en accédant à l'URL du site via un navigateur ou en utilisant des outils en ligne de commande comme curl.

</details>

<details><summary>Verification des logs</summary>
<br>

![image](https://github.com/user-attachments/assets/3b26bb98-8537-4c41-9785-2dfd76bb1d98)

</details>

<details><summary>Vérification du blog en statique</summary>
<br>

![image](https://github.com/user-attachments/assets/884338d6-0fcc-423f-aa90-621016641e4b)

</details>

## Installation de la base de données (MariaDB)
### Récupération de l'adresse IP de la base de données
La base de données MariaDB doit être accessible pour que l'application web puisse y récupérer des informations. L'adresse IP du conteneur MariaDB est nécessaire pour configurer la connexion depuis le serveur PHP.db : 

![image](https://github.com/user-attachments/assets/569dfc94-a9e4-4199-b85a-ad99242e4f66)


<details><summary>Vérification de la base de données </summary>
<br>

![image](https://github.com/user-attachments/assets/b894081c-da68-422e-9e0a-e3f57a31016e)

</details>

<details><summary>Vérification de la page products</summary>
<br>

![image](https://github.com/user-attachments/assets/1d8d5a32-1ade-4f6a-b662-99eb9a617a10)
La page products.php doit afficher les produits récupérés depuis la base de données. Cela vérifie non seulement que la connexion à la base de données est correcte, mais aussi que le serveur PHP fonctionne comme prévu.

</details>

### Fichier docker-compose
Le fichier docker-compose.yml permet de définir et de gérer plusieurs services Docker (Nginx, PHP, MariaDB, et DNS) de manière coordonnée. Docker Compose simplifie le processus de lancement de ces conteneurs, en définissant leurs dépendances, réseaux, volumes, et variables d'environnement.

```
services:
  nginx:
    image: nginx:latest
    container_name: nginx
    ports:
      - "80:80"
    volumes:
      - ./web/html:/var/www/html
      - ./web/nginx.conf:/etc/nginx/nginx.conf
    depends_on:
      - php
    networks:
      - dmz

  php:
    build: ./php
    image: php:custom
    container_name: php
    volumes:
      - ./web/html:/var/www/html
    depends_on:
      - mariadb
    env_file:
      - ./db/db.env
    networks:
      - dmz

  mariadb:
    image: mariadb:latest
    container_name: mariadb
    env_file:
      - ./db/db.env
    ports:
      - "3306:3306"
    volumes:
      - ./db:/docker-entrypoint-initdb.d/
      - ./db/data:/var/lib/mysql
    networks:
      - dmz

  dns:
    image: internetsystemsconsortium/bind9:9.18
    container_name: dns
    ports:
      - "53:53/tcp"
      - "53:53/udp"
    volumes:
      - ./dnsConfig/named.conf:/etc/bind/named.conf
      - ./dnsConfig/l1-20.ephec-ti.be.zone:/etc/bind/l1-20.ephec-ti.be.zone
      - ./dnsConfig/l1-20.ephec-ti.be.zone.signed:/etc/bind/l1-20.ephec-ti.be.zone.signed
    networks:
      - dmz
    environment:
      - TZ=Europe/Brussels
    restart: unless-stopped

networks:
  dmz:
```

### Explications du fichier docker-compose
* nginx : Ce service représente le serveur web. Il expose le port 80 pour servir les pages web et utilise un volume pour monter les fichiers de configuration Nginx et les fichiers HTML.
* php : Ce service exécute PHP, nécessaire pour générer des pages dynamiques. Il dépend de MariaDB pour la gestion des données et utilise un volume pour partager les fichiers HTML avec Nginx.
* mariadb : Ce service est la base de données. Il expose le port 3306 pour permettre la connexion avec PHP et utilise des volumes pour persister les données et exécuter des scripts SQL au démarrage.
* dns : Ce service gère le serveur DNS Bind9. Il expose les ports 53 (TCP/UDP) et utilise des volumes pour monter les fichiers de configuration et les fichiers de zone DNS signés.
* Le réseau dmz est utilisé pour isoler les services tout en permettant la communication entre eux.
