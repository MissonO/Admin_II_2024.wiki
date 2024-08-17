<details><summary>Fichier de backup créé : </summary>
<br>

![image](https://github.com/user-attachments/assets/99632817-d62c-4f0f-83f2-92f3d37e07de)

</details>


<details><summary>Certificat</summary>
<br>

![image](https://github.com/user-attachments/assets/6e678f1c-5016-4dfe-9715-172bef5753f4)

</details>

<details><summary>Changement pare feu ports</summary>
<br> 

![image](https://github.com/user-attachments/assets/a394621a-c9e6-4752-b394-265899d4fe96)

</details>

<details><summary>Site web en http apres certificats</summary> 
<br>

![image](https://github.com/user-attachments/assets/79746d1f-36c9-4538-b275-650ef6f4ec1d)

</details>

<details><summary>Autorisation de cerbot</summary>
<br>

![image](https://github.com/user-attachments/assets/c5e4e25f-a13f-4737-b2d0-8f4e47d095cb)

</details>

<details><summary>Apres certbot</summary>
<br>

![image](https://github.com/user-attachments/assets/8c112528-b2c6-48f3-a46d-550f0b86895a)

</details>

<details><summary>Mise a jour du Dockerfile :</summary>
<br>
 
```

FROM nginx

RUN apt update

RUN apt install -y certbot python3-certbot-nginx

COPY nginx.conf /etc/nginx/nginx.conf
```

</details>

<details><summary>Certificat manuel</summary>
<br> 

![image](https://github.com/user-attachments/assets/25998ae3-f464-4e12-920e-8efcbe4be316)

</details>

<details><summary>Sécurisation du domaine (blog) :</summary> 
<br>

![image](https://github.com/user-attachments/assets/233f00e5-2c87-4d25-b93f-2316ef390836)

</details>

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

## Sécurisation des données : 

### Isolation de la base de données : 

Deux réseaux ont été créés afin de ne pas laisser les communications avec l'extérieur accéder à la base de données dans le fichier `docker-compose.yml`

Suite à cela on peux essayer d'entrer en contact avec la base de données depuis le container nginx, le résultat sera négatif : 
<details><summary>Résultat</summary>
<br>

![image](https://github.com/user-attachments/assets/6f343236-78c3-4903-a41b-e8c73a95d703)

</details>

