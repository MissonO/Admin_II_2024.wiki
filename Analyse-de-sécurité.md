## Hôte Docker (VPS)

<details><summary>Scéma réseau</summary>
<br>

![image](https://github.com/user-attachments/assets/444b794b-08fb-4a72-b22a-159c7494eb13)

</details>

Pare-feu : 

Connexions autorisées : 

* De l'internet vesr nginx (port 80)
Afin de pouvoir accéder au site internet.

* De l'internet au dns

* De nginx à php : 
Transmet les requetes au serveur php.

* De php a mariadb : 
Php interagit avec la base de données afin de récupérer les produits.

Connexions fermées : 

Le réseau db est fermé de l'internet afin de réduire les risques d'attaques directes.

### 1. Identification des biens à protéger

- Protéger les données (fichiers de configuration, bases de données, etc.)
- Protéger la connexion au VPS (SSH, accès administratifs)
- **Adresse IPv4** : 51.178.141.71

### 2. Liste des vulnérabilités et menaces pesant sur ces biens

- **Attaque par force brute sur le SSH** : Les attaquants peuvent essayer de deviner les identifiants d'accès.
- **Attaque DDOS** : Saturer le VPS pour le rendre indisponible.
- **Erreur humaine** : Mauvaise configuration, suppression de fichiers critiques.
- **Failles dans le système** : Vulnérabilités logicielles non corrigées.

### 3. Évaluation des risques

| # | Menace | Probabilité | Impact | Estimation du risque | Contre mesure |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| 1  | Attaque par force brute sur le SSH  | Moyen | Élevé | Élevé | **Modifier le port SSH, désactiver root, utiliser des clés SSH, configurer fail2ban** |
| 2  | Attaque DDOS  | Faible| Élevé | Moyen | **Mise en place d'un pare-feu, limitation du trafic par IP, Cloudflare** |
| 3  | Erreur humaine  | Élevé | Moyen | Moyen | **Politique de sauvegarde, contrôle des accès, formation** | 
| 4  | Faille dans le système  | Faible | Moyen | Faible | **Mise à jour régulière des systèmes, surveillance des CVEs** | 

### 4. Contre-mesures mises en œuvre pour contrer les risques

<details><summary>Sécurisation du SSH :</summary>
<br>

- Modification du port d'écoute SSH
- Utilisation des clés SSH pour l'authentification
- Désactivation de l'utilisateur root
- Configuration du pare-feu pour limiter l'accès SSH
</details>

<details><summary>Mises à jour régulières :</summary>
<br>

- Application d'une politique de mise à jour régulière du système d'exploitation et des packages pour corriger les vulnérabilités.
</details>

### 5. Risques résiduels et organisation de la réaction en cas d’incident

- **Détection** : Surveillance des logs.
- **Réaction** : En cas d'incident, bloquer les IP suspectes, réinitialiser les accès compromis.
- **Récupération** : Mise en place de sauvegardes régulières, vérification de l'intégrité des fichiers après incident.

### 6. Évaluation et maintien des contre-mesures

- **Évaluation régulière** des politiques de sécurité.
- **Tests de pénétration** périodiques pour identifier les nouvelles vulnérabilités.
- **Mise à jour continue** des configurations de sécurité et des politiques de protection.

## Service DNS

### 1. Identification des biens à protéger

- Serveur DNS (fournit les informations de résolution pour le domaine)
- Cache DNS (protéger contre l'empoisonnement et les attaques de cache)

### 2. Liste des vulnérabilités et menaces pesant sur ces biens

- **Empoisonnement du cache** : L'attaque consiste à insérer de fausses informations dans le cache DNS.
- **DNS spoofing** : Rediriger les utilisateurs vers un serveur malveillant en modifiant les réponses DNS.
- **Attaque DDOS** : Saturer le serveur DNS pour le rendre indisponible.

### 3. Évaluation des risques

| # | Menace | Probabilité | Impact | Estimation du risque | Contre mesure |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| 1  | Empoisonnement du cache | Moyen | Élevé | Élevé | **Mise en place de DNSSEC, désactivation de la récursivité** |
| 2  | Attaque DDOS  | Faible| Élevé | Moyen | **Utilisation de services de protection DNS tiers, limitation du trafic** |
| 3  | DNS spoofing | Faible | Élevé | Élevé | **DNSSEC, validation stricte des enregistrements DNS** | 

### 4. Contre-mesures mises en œuvre pour contrer les risques

<details><summary>DNSSEC :</summary>
<br>

- Mise en place de **DNSSEC** pour authentifier les réponses DNS et prévenir les attaques de spoofing.
- **Désactivation de la récursivité** sur le serveur DNS pour limiter l'exposition aux attaques.
</details>

### 5. Risques résiduels et organisation de la réaction en cas d’incident

- **Détection** : Surveillance des logs DNS pour détecter les tentatives d'empoisonnement ou de spoofing.
- **Réaction** : Mise à jour des enregistrements DNS, réinitialisation du cache.
- **Récupération** : Vérification de l'intégrité des enregistrements DNS après incident.

### 6. Évaluation et maintien des contre-mesures

- **Audit régulier** des enregistrements DNS et des configurations de sécurité.
- **Mise à jour continue** des certificats DNSSEC et des configurations de sécurité.

## Service Web

### 1. Identification des biens à protéger

- Serveur Web (héberge le site)
- Base de données (liée aux applications web)
- Certificats SSL/TLS

### 2. Liste des vulnérabilités et menaces pesant sur ces biens

- **Injection SQL** : Insertion de requêtes malveillantes via les entrées utilisateur.
- **Attaque par force brute** : Tentative de connexion répétée pour deviner les identifiants.
- **Vulnérabilité des certificats** : Expiration ou mauvaise configuration des certificats SSL/TLS.
- **Faille de configuration** : Mauvaise configuration du serveur web, exposant des informations sensibles.

### 3. Évaluation des risques

| # | Menace | Probabilité | Impact | Estimation du risque | Contre mesure |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| 1  | Injection SQL | Moyen | Élevé | Élevé | **Validation des entrées, isolation réseau de la base de données** |
| 2  | Faille de configuration  | Moyen | Élevé | Moyen | **Vérification régulière des configurations** |
| 3  | Attaque par force brute | Faible | Élevé | Élevé | **Limitation des tentatives de connexion** | 
| 4  | Vulnérabilité des certificats | Moyen | Moyen | Moyen | **Renouvellement automatique des certificats via Let's Encrypt, surveillance des expirations** |

### 4. Contre-mesures mises en œuvre pour contrer les risques

<details><summary>Isolation réseau de la base de données :</summary>
<br>

- **Segmentation réseau** : Deux réseaux distincts ont été créés pour isoler la base de données du serveur web. Le serveur web communique avec la base de données via un réseau dédié (**db_net**), tandis que les communications externes passent par un réseau DMZ (**dmz**).

</details>

<details><summary>Pare-feu et certificats :</summary>
<br>

- **Pare-feu d'application web (WAF)** pour bloquer les injections SQL et autres attaques.
- **Certificats SSL/TLS** : Utilisation de Let's Encrypt pour des certificats à jour et renouvellement automatique.
</details>

### 5. Risques résiduels et organisation de la réaction en cas d’incident

- **Détection** : Surveillance des logs du serveur web et des applications pour détecter les attaques, notamment les tentatives d'injection SQL ou d'accès non autorisé à la base de données.
- **Réaction** : Blocage des IP suspectes, réinitialisation des configurations vulnérables, segmentation supplémentaire si nécessaire.
- **Récupération** : Mise en place de sauvegardes régulières, vérification de l'intégrité des données de la base de données.

### 6. Évaluation et maintien des contre-mesures

- **Audits réguliers** des configurations de sécurité web et des réseaux segmentés.
- **Tests de pénétration** pour identifier les nouvelles vulnérabilités, en particulier sur la séparation des réseaux.
- **Mise à jour continue** des configurations, des certificats SSL/TLS, et des règles de pare-feu pour renforcer la sécurité du service web et de la base de données.

## Service Mail

### 1. Identification des biens à protéger

- **Serveur Mail** (gère l'envoi et la réception des emails)
- **Données des utilisateurs** (adresses email, mots de passe, contenu des messages)
- **Réputation du domaine** (protection contre l'envoi de spam)

### 2. Liste des vulnérabilités et menaces pesant sur ces biens

- **Phishing** : Utilisation du domaine pour envoyer des emails de phishing.
- **Usurpation d'identité** : Utilisation du domaine pour envoyer des emails frauduleux.
- **Spam** : Utilisation du serveur pour envoyer des spams, affectant la réputation du domaine.
- **Attaque par force brute** : Tentative de deviner les identifiants des comptes email.

### 3. Évaluation des risques

| # | Menace | Probabilité | Impact | Estimation du risque | Contre mesure |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| 1  | Phishing | Moyen | Élevé | Élevé | **Mise en place de SPF, DKIM, DMARC, filtrage anti-spam** |
| 2  | Usurpation d'identité  | Faible| Élevé | Moyen | **SPF, DKIM, DMARC, surveillance des logs** |
| 3  | Spam | Moyen | Élevé | Élevé | **Filtrage anti-spam** | 
| 4  | Attaque par force brute | Faible | Moyen | Moyen | **Surveillance des logs** |

### 4. Contre-mesures mises en œuvre pour contrer les risques

<details><summary>Configuration du mail :</summary>
<br>

- **SPF** : Spécifie les serveurs autorisés à envoyer des emails pour votre domaine.
- **DKIM** : Assure que les emails sont signés numériquement pour prouver leur authenticité.
- **DMARC** : Politique d'authentification des emails pour traiter les emails suspects.
- **Filtrage anti-spam** : Configuration de SpamAssassin pour analyser et filtrer les emails entrants.
- **TLS** : Chiffrement des communications email pour sécuriser les échanges.
</details>

### 5. Risques résiduels et organisation de la réaction en cas d’incident

- **Détection** : Surveillance des logs des emails pour détecter les envois de spam ou les tentatives de phishing.
- **Réaction** : Bloquer les adresses IP suspectes, désactiver les comptes compromis.
- **Récupération** : Analyse des incidents, mise en place de mesures correctives, restauration des services.

### 6. Évaluation et maintien des contre-mesures

- **Vérification régulière** des configurations SPF, DKIM, et DMARC.
- **Tests réguliers** pour évaluer l'efficacité du filtrage anti-spam.
- **Mise à jour continue** des configurations de sécurité.
