## Hôte Docker (VPS)

### 1. Identification des biens à protéger

Protéger les données
Protéger la connexion au VPS
* Adresse IPv4 : 51.178.141.71

### 2. Liste des vulnérabilités et menaces pesant sur ces biens

* Attaque par force brute sur le SSH
* Attaque DDOS
* Erreur humaine
* Failles dans le système

### 3. Evaluation des risques

| # | Menace | Probabilité | Impact | Estimation du risque | Contre mesure |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| 1  | Attaque par force brute sur le SSH  | Moyen | Elevé | Elevé | |
| 2  | Attaque DDOS  | Faible| Elevé | Moyen | |
| 3  | Erreur humaine  | Elevé | Moyen | Moyen | | 
| 4  | Faille dans le système  | Faible | Moyen | Faible | | 

### 4. Contre-mesures mises en œuvre pour contrer les risques

<details><summary>Sécurisation du SSH : </summary>
<br>

* Modification du port d'écoute SSH
* Restreindre les droits utilisateur
* Désactivation du l'utilisateur root
* Configuration du pare-feu
* Installation et configuration de fail2ban
</details>

<details><summary>Mise à jour régulières</summary>
<br>

* Application d'une politique de mise à jour régulière du système d'exploitation
</details>


### 5. Risques résiduels et organisation de la réaction en cas d’incident (détection, réaction et récupération)
### 6. Evaluation et maintien des contre-mesures

## Service DNS

### 1. Identification des biens à protéger

* Serveur DNS
* Cache DNS

### 2. Liste des vulnérabilités et menaces pesant sur ces biens

* Empoisonnement du cache
* DNS spoofing
* Attaque DDOS

### 3. Evaluation des risques

| # | Menace | Probabilité | Impact | Estimation du risque | Contre mesure |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| 1  | Empoisonnement du cache | Moyen | Elevé | Elevé | |
| 2  | Attaque DDOS  | Faible| Elevé | Moyen | |
| 3  | DNS spoofing | Faible | Elevé | Elevé | | 


### 4. Contre-mesures mises en œuvre pour contrer les risques

<details><summary>DNSSEC : </summary>
<br>

* Mise en place de DNSSEC pour authentifier les réponses DNS
</details>
### 5. Risques résiduels et organisation de la réaction en cas d’incident (détection, réaction et récupération)
### 6. Evaluation et maintien des contre-mesures

## Service Web

### 1. Identification des biens à protéger

* Serveur Web

### 2. Liste des vulnérabilités et menaces pesant sur ces biens

* Injection SQl
* Attaque par force brute
* Vulnérabilité des certificats
* Faille de configuration

### 3. Evaluation des risques

| # | Menace | Probabilité | Impact | Estimation du risque | Contre mesure |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| 1  | Injection SQL | Moyen | Elevé | Elevé | |
| 2  | Faille de configuration  | Faible| Elevé | Moyen | |
| 3  | Attaque par force brute | Faible | Elevé | Elevé | | 
| 4  | Faille ce configuration | Moyen | Moyen | Moyen | |

### 4. Contre-mesures mises en œuvre pour contrer les risques

<details><summary>Configuration du pare-feu</summary>
<br>

* Configuration du pare-feu afin de bloquer les injections SQL
</details>

### 5. Risques résiduels et organisation de la réaction en cas d’incident (détection, réaction et récupération)
### 6. Evaluation et maintien des contre-mesures

## Service Mail

### 1. Identification des biens à protéger
### 2. Liste des vulnérabilités et menaces pesant sur ces biens
### 3. Evaluation des risques
### 4. Contre-mesures mises en œuvre pour contrer les risques
### 5. Risques résiduels et organisation de la réaction en cas d’incident (détection, réaction et récupération)
### 6. Evaluation et maintien des contre-mesures