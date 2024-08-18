## 1. Créer et publier une image Docker sur DockerHub

<details><summary>Video</summary>
<br>

[Enregistrement-20240819_011139.webm](https://github.com/user-attachments/assets/08b7ebd5-860f-476e-acfb-6f3d9ab28448)

</details>

### 1.1 Création de l'image Docker

1. Créer un fichier `Dockerfile` avec le contenu suivant :
   ```Dockerfile
   FROM nginx:1.25.4
   COPY ./index.html /usr/share/nginx/html/
   ```

2. Construire l'image Docker avec la commande suivante :
   ```bash
   docker build -t <votre_user_docker_hub>/mon_image:1.0 .
   ```

![image](https://github.com/user-attachments/assets/29c8750d-ac0d-4006-bb94-3296f3dec18e)

### 1.2 Publication de l'image sur Docker Hub
1. Se connecter à Docker Hub à l'aide de ses identifiants :
   ```
   docker login
   ```
2. Pousser l'image Docker sur Docker Hub avec la commande suivante :
   ```
   docker push <votre_user_docker_hub>/mon_image:1.0
   ```

![image](https://github.com/user-attachments/assets/e3f035da-5f2c-4d97-a38f-9f778dcefe89)

## 2. Initialisation de Docker Swarm

### 2.1 Qu'est-ce que Docker Swarm ?
[Source](https://docs.docker.com/engine/swarm/)

Docker Swarm est un outil d'orchestration de conteneurs qui permet de gérer un cluster de Docker. Il transforme plusieurs hôtes Docker en un seul cluster logique, ce qui facilite la gestion et le déploiement de services à grande échelle. Dans un cluster Swarm, vous avez deux types de nœuds : les **managers**, qui contrôlent l'état du cluster, et les **workers**, qui exécutent les tâches assignées par les managers.

### 2.2 Initialisation du Swarm
1. Sur le VPS (qui agira en tant que manager), exécuter la commande suivante pour initialiser le Swarm :
   ```bash
   docker swarm init
   ```
   Cette commande génère un token pour ajouter d'autres nœuds au cluster.

### 2.3 Ajouter des nœuds au Swarm
Pour ajouter d'autres VPS au Swarm, exécuter la commande suivante sur chaque VPS (autre que le manager) :
   ```bash
   docker swarm join --token <token> <ip_manager>:2377
   ```

Pour vérifier que les nœuds sont bien connectés au Swarm, utiliser la commande :
   ```bash
   docker node ls
   ```

## 3. Déployer un service Docker sur le Swarm

### 3.1 Qu'est-ce qu'un service dans Docker Swarm ?
Un **service** dans Docker Swarm est une définition d'une application conteneurisée. Un service peut avoir plusieurs instances (réplicas) réparties sur différents nœuds du Swarm. Cela permet d'assurer la disponibilité et la résilience de l'application, car même si un nœud tombe en panne, les autres nœuds continueront d'exécuter les réplicas du service.

### 3.2 Créer un service avec deux réplicas
Pour créer un service Nginx avec deux réplicas, exécuter la commande suivante sur le VPS manager :
   ```bash
   docker service create --name web -p 8080:80 --replicas 2 <votre_user_docker_hub>/mon_image:1.0
   ```

![image](https://github.com/user-attachments/assets/890182af-f73a-4231-bbd7-2668706b44d4)

### 3.3 Gérer les services
- **Vérifier les services en cours d'exécution** :
   ```bash
   docker service ls
   ```

- **Inspecter un service en détail** :
   ```bash
   docker service inspect --pretty web
   ```

- **Redimensionner le service (scaling)** :
   ```bash
   docker service scale web=3
   ```

- **Mettre à jour l'image d'un service sans interruption** : 
   ```bash
   docker service update --image=<votre_user_docker_hub>/mon_image:1.1 web
   ```

## 4. Configuration du Round Robin DNS

### 4.1 Qu'est-ce que le Round Robin DNS ?
Le **round-robin DNS** est une technique simple de répartition de charge qui consiste à associer plusieurs adresses IP à un même nom de domaine. Lorsque les utilisateurs effectuent une requête DNS, le serveur DNS retourne les adresses IP en alternance (de manière circulaire). Cela permet de distribuer les requêtes entre plusieurs serveurs, améliorant ainsi la répartition de la charge et la résilience.

### 4.2 Mise en place du Round Robin dans la zone DNS
Pour configurer le round-robin DNS, il faut modifier le fichier de zone DNS en ajoutant plusieurs enregistrements A pour le même nom de domaine.

Voici un exemple de fichier de zone avec round-robin DNS :

```plaintext
$ORIGIN l1-20.ephec-ti.be.
$TTL 300
@   IN  SOA ns.l1-20.ephec-ti.be. admin.ephec-ti.be (
                2024081011 ; Serial
                3600       ; Refresh
                1800       ; Retry
                604800     ; Expire
                300 )      ; Minimum TTL
; Name Servers
@   IN  NS ns.l1-20.ephec-ti.be.

; Machines
ns      IN A 51.178.141.71
ns      IN A 100.100.100.100    ; Ajout de la nouvelle IP pour le round-robin
www     IN A 51.178.141.71
www     IN A 100.100.100.100    ; Ajout de la nouvelle IP pour le round-robin

; Autres enregistrements
mail    IN A 51.178.141.71
blog    IN CNAME www.l1-20.ephec-ti.be.
```

### 4.3 Ajustement du TTL
Le **TTL (Time To Live)** est la durée pendant laquelle une réponse DNS est mise en cache par les clients et les serveurs DNS intermédiaires. Dans le contexte du round-robin, un TTL plus court (ici, 300 secondes) permet de réagir plus rapidement en cas de panne d'un serveur.
Dans cet exemple, le TTL a été ajusté à 300 secondes (5 minutes), permettant un rafraîchissement fréquent du cache DNS.

