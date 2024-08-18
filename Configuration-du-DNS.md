## 1. Mise en place du serveur autoritaire

## Vidéo de présentation 

<details><summary>Vidéo</summary>
<br>

[demoDns.webm](https://github.com/user-attachments/assets/9eb0ee52-66e4-45c8-aa4c-5d9331af0d70)

</details>

### 1.1 Configuration du mode autoritaire

Le fichier named.conf est la configuration principale de Bind9. Il spécifie des options générales pour le serveur DNS, notamment la désactivation de la récursion (pour empêcher que le serveur DNS ne résolve des noms externes, renforçant ainsi la sécurité) et l'interdiction du transfert de zone (pour éviter que les informations DNS ne soient dupliquées vers d'autres serveurs non autorisés).

Fichier named.conf : 
```
options {
  directory "/var/cache/bind";
  // version statement for security to avoid hacking known weaknesses
  // if the real version number is revealed
  version "not currently available";
  allow-query { any; };
  allow-query-cache { none; };
  recursion no;
};

zone "l1-20.ephec-ti.be." {
  type master;
  file "/etc/bind/l1-20.zone";
  allow-transfer {
    none;
  };
};
```
Le fichier de zone l1-20.zone définit les enregistrements DNS pour la zone l1-20.ephec-ti.be. Ces enregistrements incluent le SOA (Start of Authority), les enregistrements de serveurs de noms (NS), et les adresses IP associées aux noms de machines (A records).

Fichier de zone l1-20.zone : 
```
$TTL 86400
@   IN  SOA ns.l1-20.ephec-ti.be. admin.ephec-ti.be. (
                2024081010 ; Serial
                3600       ; Refresh
                1800       ; Retry
                604800     ; Expire
                86400 )    ; Minimum TTL

; Name Servers
@                   IN  NS ns.l1-20.ephec-ti.be.

; Machines
ns                  IN  A   51.178.141.71
www                 IN  A   51.178.141.71
mail                IN  A   51.178.141.71

; Delegation zone
l1-20               IN  NS ns.l1-20.ephec-ti.be.
ns.l1-20            IN  A   51.178.141.71

```

Pour mettre en place le serveur DNS dans un container Docker, la commande suivante est utilisée. Elle monte les fichiers de configuration nécessaires dans le container et mappe les ports DNS standards (53) sur le VPS.

Commande pour monter le container docker : 
```
docker run \
    -d \
    -p 53:53/udp \
    -p 53:53/tcp \
    --mount type=bind,source=/home/oscar/Admin_II_2024/dnsConfig/named.conf,target=/etc/bind/named.conf \
    --mount type=bind,source=/home/oscar/Admin_II_2024/dnsConfig/l1-20.ephec-ti.be.zone,target=/etc/bind/l1-20.ephec-ti.be.zone \
    internetsystemsconsortium/bind9:9.18
```

Afin de vérifier la mise en place du container, la commande `dig` à été utilisée : 
<details><summary>Capture d'écran</summary>
<br>

![image](https://github.com/user-attachments/assets/79b67408-bc58-4d93-b211-b7f09d5fefe3)
</details>


### Questions 

<details><summary>Pourquoi interdit-on la récursion ?</summary>
<br>

La récursivité est désactivée afin de renforcer la sécurité et prévenir des attaques DDOS. Cela permet de limiter l'exposition aux requêtes malveillantes.

Sources : 
* [DNS récursif vs DNS faisant autorité : quelle est la différence ?](https://www.digicert.com/fr/faq/dns/recursive-and-authoritative-dns-differences)
* [Faire d'avantage pour prévnir les attaques DDoS au DNS](https://www.icann.org/fr/blogs/details/do-more-to-prevent-dns-ddos-attacks-3-4-2013-fr)
</details>

<details><summary>Devez-vous configurer une zone inverse pour votre sous-domaine ? Pourquoi ?</summary>
<br>

Il n'est pas nécessaire de configurer une zone inverse pour le sous-domaine car les ips sont gérées par un tiers (ovh).
</details>

1.2 Construction d'une image pour le serveur autoritaire

Fichier Dockerfile : 
Celui-ci va permettre d'automatiser les différentes étapes faites précédemment en : 
* Prenant l'image de bind9 choisie
* Copiant les fichiers named.conf et de zone dans le conteneur
* Démarrant le service bind avec les logs visibles via docker
```

FROM internetsystemsconsortium/bind9:9.18

ADD named.conf /etc/bind/named.conf
ADD l1-20.zone /etc/bind/l1-20.ephec-ti.be.zone
RUN chown -R bind:bind /etc/bind/

CMD["/usr/sbin/named", "-g", "-c", "/etc/bind/named.conf", "-u", "bind"]
```

1.3 Délégation de la zone : 

Pour rendre la zone accessible au reste du monde, il est nécessaire de déléguer la gestion de la zone l1-20.ephec-ti.be au serveur DNS autoritaire. Cela se fait en ajoutant un enregistrement NS pour le domaine et un enregistrement A (Glue Record) pour pointer vers l'adresse IP du serveur DNS.

```
l1-20.ephec-ti.be      IN    NS    ns.l1-20.ephec-ti.be.
ns.l1-20.ephec-ti.be.  IN    A     51.178.141.71
```

2. Sécurisation DNSSEC

2.1 Génération des clés et signature de la zone 
Génération des clés avec les commandes : 
```
dnssec-keygen -a RSASHA256 -b 2048 -n ZONE l1-20.ephec-ti.be
dnssec-keygen -f KSK -a RSASHA256 -b 2048 -n ZONE l1-20.ephec-ti.be
```

Une fois les clés générées, elles doivent être ajoutées dans le fichier de zone et la signature de la zone doit être effectuée.

Ajout des lignes suivantes dans le fichier de zone puis redémarrage du container Docker :

```
inline-signing yes;
dnssec-policy default;
```

Signature de la zone avec la clé et la KSK : `dnssec-signzone -A -e 2024081500 -N INCREMENT -o l1-20.ephec-ti.be -t /home/oscar/Admin_II_2024/dnsConfig/l1-20.ephec-ti.be.zone /home/oscar/Admin_II_2024/dnsConfig/Kl1-20.ephec-ti.be.+008+01126.key /home/oscar/Admin_II_2024/dnsConfig/Kl1-20.ephec-ti.be.+008+38926.key`

![image](https://github.com/user-attachments/assets/dafb39a0-eb65-436b-99a7-cc2c12dc1151)


2.2 Validation de la clé publique via la zone parente

Pour assurer la chaîne de confiance, il est nécessaire de fournir un enregistrement DS à la zone parente. Cet enregistrement permet de valider la clé publique de la zone signée.

Récupération du DS record avec la commande `dnssec-fromkey <fichierCléPrivée>` : 

`l1-20.ephec-ti.be. IN DS 45483 8 2 758E6DDE820F4B793F09A44FC8081CABA9696763114490D0EA6C714BD79BAC9C`

2.3 Test de la sécurisation de la zone DNS

<details><summary>Avec `dig` :</summary>
<br> 

![image](https://github.com/user-attachments/assets/d63aa064-f00f-487d-a6f7-b771083567bc)

</details>

<details><summary>Avec `delv`: </summary>
<br>

![image](https://github.com/user-attachments/assets/8643e886-6a42-460d-a38f-08cf6c8e3a53)

</details>