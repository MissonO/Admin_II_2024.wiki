Travail dans un dossier `/web` dédié

Lancement d'un conteneur nginx classique : 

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