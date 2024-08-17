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