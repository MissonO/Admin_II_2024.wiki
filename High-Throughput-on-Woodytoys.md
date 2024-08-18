# TP9 : High Throughput on Woodytoys

## 1. Docker Stack

### 1.1 Déployer Woodytoys sur Swarm

. **Préparer le fichier `docker-compose.yml`** : 
   - Adaptez le fichier `docker-compose.yml` pour qu'il soit compatible avec Docker Stack. Remplacez les sections `build` par des références à des images Docker publiées sur Docker Hub. Par exemple, remplacez la section `build: .` par `image: <votre_dockerhub_repo>/woodytoys:latest`.

   Exemple d'adaptation du fichier `docker-compose.yml` :

   ```yaml
   services:
     nginx:
       image: nginx:latest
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
       image: oscarephec/php:custom
       healthcheck:
         test: ["CMD", "curl", "-f", "http://localhost"]
         interval: 30s
         timeout: 10s
         retries: 3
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
       deploy:
         placement:
           constraints:
             - node.role == manager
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
       external: true
     db_net:
       external: true
```

Créer l'image php personnalisée et la publier : 

<details>
<br>

![image](https://github.com/user-attachments/assets/faab2953-5a7e-440e-afff-fa43174a5266)

![image](https://github.com/user-attachments/assets/60ce5761-794e-45cf-bb7a-39195b0556d0)

</details>

Lancer la stack : 

![image](https://github.com/user-attachments/assets/a5053aab-bd94-49db-93e1-9deb3d1e5fa1)

Analyse des limitations avec `time wget -r "url"`

![image](https://github.com/user-attachments/assets/d914565a-bf6e-43c8-8510-17549f1bafb4)

### Mise en place d'une cache avec Redis

Ajouter dans le docker-compose : 
```
  redis:
    image: redis:alpine
    networks:
      - db_net
```
Lui donner accès au réseau db_net afin qu'il puisse accéder au back.

Il faut aussi modifier le fichier products.php afin d'intégrer redis et modifier le dockerfile php puis le re-publier : 
<details>
<br>

```
  GNU nano 7.2                                                                                      web/html/www/products.php
<html>
<style>
    table,
    th,
    td {
        padding: 10px;
        border: 1px solid black;
        border-collapse: collapse;
    }
</style>

<head>
    <title>Catalogue WoodyToys</title>
</head>

<body>
    <h1>Catalogue WoodyToys</h1>

    <?php
        $redis = new Redis();
        $redis->connect('redis', 6379);

        // Vérifier si la connexion a réussi
        if (!$redis->ping()) {
                die("Échec de la connexion à Redis");
        }

    // Clé de cache pour les produits
    $cacheKey = 'products_catalogue';
    $cachedProducts = $redis->get($cacheKey);

    if ($cachedProducts) {
        // Si les données sont dans le cache, les récupérer
        $products = json_decode($cachedProducts, true);
        echo "<p>Données récupérées du cache</p>";
    } else {
        $dbname = getenv('MYSQL_DATABASE');
        $dbuser = getenv('MYSQL_USER');
        $dbpass = getenv('MYSQL_PASSWORD');
        $dbhost = getenv('DB_HOST') ?: 'mariadb';
        $connect = mysqli_connect($dbhost, $dbuser, $dbpass) or die("Unable to connect to '$dbhost'");
        mysqli_select_db($connect, $dbname) or die("Could not open the database '$dbname'");

        $result = mysqli_query($connect, "SELECT id, product_name, product_price FROM products");

        if (!$result) {
            die("Error executing query: " . mysqli_error($connect));
        }

        $products = [];

        // Stocker les résultats de la requête SQL dans le tableau et l'afficher
        while ($row = mysqli_fetch_assoc($result)) {
            $products[] = $row; // Ajouter les résultats au tableau $products
        }

        // Stocker les données dans Redis pour 60 secondes
        $redis->setex($cacheKey, 60, json_encode($products));
        echo "<p>Données récupérées de la base de données et stockées dans le cache</p>";
    }
    ?>

    <table>
        <tr>
            <th>Numéro de produit</th>
            <th>Descriptif</th>
            <th>Prix</th>
        </tr>

        <?php
        foreach ($products as $product) {
            echo "<tr><th>" . $product['id'] . "</th> <th>" . $product['product_name'] . "</th> <th>" . $product['product_price'] . "</th></tr>";
        }
        ?>

    </table>
</body>

</html>
```
</details>

On obtient alors un service redis qui interragit avec notre back et donc une cache pour notre site : 
![image](https://github.com/user-attachments/assets/de60db7f-a16f-434a-81c8-55c9ffa2316b)

### CDN 

Mise en place d'un cdn gcore : 
<details>
<br>

![image](https://github.com/user-attachments/assets/7007f0b9-e876-4e90-a979-325b021a7644)

</details>

### Optimisation de la base de données

Identifier les limitations :

La base de données à souvent une forte charge. Une solution pour améliorer les performances est la réplication de base de données.

Réplication de base de données :

Avantage : La réplication permet de répartir les charges de lecture sur plusieurs instances de la base de données (réplicas), ce qui améliore la disponibilité et les performances.
Inconvénient : La gestion de la réplication peut introduire des problèmes de cohérence des données en cas de latence entre le master et les slaves.
Particularité : Il est possible de configurer la réplication de manière asynchrone (les écritures sont répliquées après coup) ou synchrone (les écritures doivent être répliquées avant de valider l'opération).
