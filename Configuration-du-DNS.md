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