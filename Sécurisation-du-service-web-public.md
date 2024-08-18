# Sécurisation du service web public

## Vidéo de présentation 

<details><summary>Vidéo</summary>
<br>

[demoDns.webm](https://github.com/user-attachments/assets/9eb0ee52-66e4-45c8-aa4c-5d9331af0d70)

</details>

### 1. Sauvegarde des données
Il est essentiel de mettre en place un mécanisme de sauvegarde pour les données critiques, comme les fichiers de configuration ou les bases de données. Le fichier de backup est créé pour assurer la persistance des données en cas de problème avec les services ou les conteneurs Docker.
<details><summary>Fichier de backup créé : </summary>
<br>

![image](https://github.com/user-attachments/assets/99632817-d62c-4f0f-83f2-92f3d37e07de)

</details>

### 2. Obtention et installation du certificat SSL
La sécurisation des communications entre le serveur web et les utilisateurs est réalisée en obtenant un certificat SSL. Ce certificat assure que les données échangées sont cryptées et que le serveur web est authentifié.
<details><summary>Certificat</summary>
<br>

![image](https://github.com/user-attachments/assets/6e678f1c-5016-4dfe-9715-172bef5753f4)

</details>

### 3. Configuration du pare-feu
La configuration du pare-feu est une étape cruciale pour limiter les ports ouverts et restreindre les accès aux services nécessaires uniquement. Après l'installation du certificat SSL, les règles du pare-feu doivent être ajustées pour permettre le trafic sur les ports 80 (HTTP) et 443 (HTTPS).
<details><summary>Changement pare feu ports</summary>
<br> 

![image](https://github.com/user-attachments/assets/a394621a-c9e6-4752-b394-265899d4fe96)

</details>

### 4. Passage au HTTPS
Une fois le certificat SSL installé, le site web passe du protocole HTTP au protocole HTTPS, assurant ainsi la confidentialité et l'intégrité des données échangées. Il est important de vérifier que le site est accessible en HTTPS et que les certificats sont correctement configurés.

<details><summary>Site web en https après certificats</summary> 
<br>

![image](https://github.com/user-attachments/assets/79746d1f-36c9-4538-b275-650ef6f4ec1d)

</details>

### 5. Utilisation de Certbot pour l'obtention et le renouvellement des certificats SSL
Certbot est un outil automatisé utilisé pour obtenir et renouveler les certificats SSL via Let's Encrypt. Il simplifie le processus d'installation des certificats et de configuration du serveur web pour qu'il utilise HTTPS.

<details><summary>Autorisation de cerbot</summary>
<br>

![image](https://github.com/user-attachments/assets/c5e4e25f-a13f-4737-b2d0-8f4e47d095cb)

</details>

Après l'exécution de Certbot, les certificats sont installés et configurés automatiquement. Il est recommandé de vérifier la configuration du serveur web après l'utilisation de Certbot pour s'assurer que tout fonctionne correctement.

<details><summary>Apres certbot</summary>
<br>

![image](https://github.com/user-attachments/assets/8c112528-b2c6-48f3-a46d-550f0b86895a)

</details>

### 6. Mise à jour du Dockerfile pour inclure Certbot
Pour automatiser le processus d'installation des certificats lors du déploiement du conteneur Nginx, le Dockerfile est mis à jour pour inclure Certbot. Cela permet d'installer les certificats SSL dès la construction de l'image Docker.

<details><summary>Mise a jour du Dockerfile :</summary>
<br>
 
```

FROM nginx

RUN apt update

RUN apt install -y certbot python3-certbot-nginx

COPY nginx.conf /etc/nginx/nginx.conf
```

</details>

### 7. Obtention manuelle d'un certificat wildcard

<details><summary>Certificat manuel</summary>
<br> 

![image](https://github.com/user-attachments/assets/25998ae3-f464-4e12-920e-8efcbe4be316)

</details>

### 8. Sécurisation des sous-domaines

<details><summary>Sécurisation du domaine (blog) :</summary> 
<br>

![image](https://github.com/user-attachments/assets/233f00e5-2c87-4d25-b93f-2316ef390836)

</details>

### 9. Fichier docker-compose pour l'implémentation des services

Fichier `docker-compose.yml` fonctionnel pour l'implémentation des services  

<details><summary>Implémentation</summary>
<br>

![image](https://github.com/user-attachments/assets/3601ff8a-108d-47ee-bdd0-ac186374d282)

</details>

```

services:
  nginx:
    image: nginx:latest
    container_name: nginx
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./web/html:/var/www/html
      - ./web/nginx.conf:/etc/nginx/nginx.conf
      - ./letsencrypt:/etc/letsencrypt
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
      - db_net

  mariadb:
    image: mariadb:latest
    container_name: mariadb
    env_file:
      - ./db/db.env
    volumes:
      - ./db:/docker-entrypoint-initdb.d/
      - ./db/data:/var/lib/mysql
      - ./db/my-resolve.cnf:/etc/mysql/conf.d/my-resolve.cnf
    networks:
      - db_net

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
  db_net:
```

### 10. Sécurisation des données : isolation de la base de données
Pour renforcer la sécurité, la base de données MariaDB est isolée dans un réseau distinct (db_net). Cela empêche tout accès direct depuis l'extérieur du conteneur Nginx, réduisant ainsi le risque d'attaques. Seuls les services autorisés peuvent interagir avec la base de données.

Après avoir configuré cette isolation, il est important de vérifier que les tentatives d'accès à la base de données depuis le conteneur Nginx échouent.

<details><summary>Résultat</summary>
<br>

![image](https://github.com/user-attachments/assets/6f343236-78c3-4903-a41b-e8c73a95d703)

</details>

