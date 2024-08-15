## 1. Mise en place du serveur autoritaire

### 1.1 Construction de l'image du serveur autoritaire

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

Commande pour monter le container docker : 
```
docker run \
    -d \
    -p 53:53/udp \
    -p 53:53/tcp \
    --mount type=bind,source=/home/oscar/Admin_II_2024/dnsConfig/named.conf,target=/etc/bind/named.conf \
    --mount type=bind,source=/home/oscar/Admin_II_2024/dnsConfig/l1-20.zone,target=/etc/bind/l1-20.zone \
    internetsystemsconsortium/bind9:9.18
```

Afin de vérifier la mise en place du container, la commande `dig` à été utilisée : 
<details><summary>Capture d'écran</summary>
<br>

<img width="457" alt="image" src="https://github.com/user-attachments/assets/3dcfb9a8-d75b-4f4e-9cf7-a4abb47dc386">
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

Il n'est pas nécessaire de configurer une zone inverse pour le sous-domaine car les ips sont gérées par un tiers (ovh)