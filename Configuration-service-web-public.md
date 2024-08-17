Travail dans un dossier `/web` dédié

Lancement d'un conteneur nginx classique : 

`docker run --name web -d -p 80:80 nginx`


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

Modification pour le virtual host : 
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

Lancement du container avec l'image personnalisée : 
` docker run -d -p 80:80 --name web --mount type=bind,source=$(pwd)/html,target=/var/www/html/ nginx_perso`

<details><summary>Verification du fonctionnement du site web</summary>
<br>

![image](https://github.com/user-attachments/assets/9011afec-be04-47f5-a9e4-8ec47f50e302)

</details>

<details><summary>Verification des logs</summary>
<br>

![image](https://github.com/user-attachments/assets/3b26bb98-8537-4c41-9785-2dfd76bb1d98)

</details>

<details><summary>Vérification du blog en statique</summary>
<br>

![image](https://github.com/user-attachments/assets/884338d6-0fcc-423f-aa90-621016641e4b)

</details>

## Installation de la db : 

Récupération de l'adressi ip de la db : 

![image](https://github.com/user-attachments/assets/569dfc94-a9e4-4199-b85a-ad99242e4f66)


<details><summary>Vérification de la base de données </summary>
<br>

![image](https://github.com/user-attachments/assets/b894081c-da68-422e-9e0a-e3f57a31016e)

</details>

<details><summary>Vérification de la page products</summary>
<br>

![image](https://github.com/user-attachments/assets/1d8d5a32-1ade-4f6a-b662-99eb9a617a10)

</details>

Fichier docker compose : 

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
