 # Rapport de Troubleshooting : Configuration du Mail et Signature DKIM

## 1. Identification des outils permettant la collecte des symptômes

Pour diagnostiquer les problèmes liés à la configuration de la signature DKIM du serveur mail, les outils suivants ont été utilisés :

* Logs du container Docker mailserver : 

Les logs détaillés de container ont permis de comprendre certaines erreurs : `docker logs mailserver -f'
Ces résultats ont plusieurs fois étés envoyé en brut dans chatGpt afin de pouvoir ressortir des données plus facilement.

* Commandes Linux et shell du container : 

Des commandes pour vérifier les autorisations des dossiers/fichiers, pour connaitre le chemin de fichiers ont été utilisées.
De plus, afin de vérifier les bind mount, un accès au shell du container à été utilisé `docker exec -it mailserver /bin/bash`. Ceci à permis de vérifier que les fichiers modifiés dans le volume local étaient modifiés dans le container et au bon emplacement.

* DKIM Validator : 

L'outil en ligne à été utilisé afin de vérifié si la signature était présente dans l'email. Un email était envoyé à une adresse mail gérée par le service et une analyse de l'email était faite pour en sortir entre-autre la signature dkim.

* DNS Tools : 

La commande `dig` fut utilisée afin de connaitre les records du dns et vérifier que ceux-ci étaient fonctionnels. De plus un test était réalisé via le site `mxtoolbox.com`

## 2. Analyse des symptômes, identification et explication du problème
Symptômes observés :

Plusieurs problèmes sont survenus. Le premier concernait la signature dkim des emails envoyés depuis user@l1-20.ephec-ti.be, celle-ci n'était pas présente.
Suite à plusieurs manipulations dont des changements dans les chemins d'accès, le message indiquant que le service opendkim ne pouvait pas accéder à la clé privée nécessaire pour signer les emails, entraînant des erreurs lors de l'envoi des mails, est apparut dans les logs de manière récurrente.

```
can't load key from /tmp/docker-mailserver/opendkim/keys/l1-20.ephec-ti.be/mail.private: Permission denied
```

<details><summary>Log complet</summary>
<br>

```
oscar@vps-c113000f:~/Admin_II_2024/mail$ docker logs mailserver -f
2024-08-18 10:35:55+00:00 INFO  start-mailserver.sh: Welcome to docker-mailserver v14.0.0
2024-08-18 10:35:55+00:00 INFO  start-mailserver.sh: Checking configuration
2024-08-18 10:35:55+00:00 INFO  start-mailserver.sh: Configuring mail server
2024-08-18 10:35:56+00:00 INFO  start-mailserver.sh: Starting daemons
2024-08-18 10:35:58+00:00 INFO  start-mailserver.sh: mail.l1-20.ephec-ti.be is up and running
2024-08-18T10:35:58.477345+00:00 mail amavis[711]: starting. /usr/sbin/amavisd at mail.l1-20.ephec-ti.be amavis-2.13.0 (20230106), Unicode aware, LC_CTYPE="C.UTF-8"
2024-08-18T10:35:58.477423+00:00 mail amavis[711]: perl=5.036000, user=, EUID: 999 (999);  group=(), EGID: 999 999 (999 999)
2024-08-18T10:35:58.494409+00:00 mail amavis[711]: Net::Server: Group Not Defined.  Defaulting to EGID '999 999'
2024-08-18T10:35:58.494472+00:00 mail amavis[711]: Net::Server: User Not Defined.  Defaulting to EUID '999'
2024-08-18T10:35:58.500968+00:00 mail amavis[711]: No ext program for   .zoo, tried: zoo
2024-08-18T10:35:58.501046+00:00 mail amavis[711]: No ext program for   .doc, tried: ripole
2024-08-18T10:35:58.501493+00:00 mail amavis[711]: No ext program for   .zst, tried: unzstd
2024-08-18T10:35:58.501528+00:00 mail amavis[711]: No decoder for       .F
2024-08-18T10:35:58.501546+00:00 mail amavis[711]: No decoder for       .doc
2024-08-18T10:35:58.501562+00:00 mail amavis[711]: No decoder for       .zoo
2024-08-18T10:35:58.501614+00:00 mail amavis[711]: No decoder for       .zst
2024-08-18T10:36:00.568470+00:00 mail postfix/submissions/smtpd[810]: connect from 248.238-176-91.adsl-dyn.isp.belgacom.be[91.176.238.248]
2024-08-18T10:36:00.603508+00:00 mail postfix/submissions/smtpd[810]: Anonymous TLS connection established from 248.238-176-91.adsl-dyn.isp.belgacom.be[91.176.238.248]: TLSv1.3 with cipher TLS_AES_256_GCM_SHA384 (256/256 bits) key-exchange X25519 server-signature ECDSA (prime256v1) server-digest SHA256
2024-08-18T10:36:01.061928+00:00 mail postfix/submissions/smtpd[810]: 0F197103DEF: client=248.238-176-91.adsl-dyn.isp.belgacom.be[91.176.238.248], sasl_method=PLAIN, sasl_username=user@l1-20.ephec-ti.be
2024-08-18T10:36:01.109734+00:00 mail postfix/sender-cleanup/cleanup[816]: 0F197103DEF: message-id=<9fb03484-4776-4b74-8524-49bbd88a2d27@l1-20.ephec-ti.be>
2024-08-18T10:36:01.109823+00:00 mail postfix/sender-cleanup/cleanup[816]: 0F197103DEF: replace: header MIME-Version: 1.0 from 248.238-176-91.adsl-dyn.isp.belgacom.be[91.176.238.248]; from=<user@l1-20.ephec-ti.be> to=<user@l1-20.ephec-ti.be> proto=ESMTP helo=<[192.168.129.45]>: MIME-Version: 1.0
2024-08-18T10:36:01.129723+00:00 mail opendkim[650]: can't load key from /tmp/docker-mailserver/opendkim/keys/l1-20.ephec-ti.be/mail.private: Permission denied
2024-08-18T10:36:01.129734+00:00 mail opendkim[650]: 0F197103DEF: error loading key 'mail._domainkey.l1-20.ephec-ti.be'
2024-08-18T10:36:01.129789+00:00 mail postfix/sender-cleanup/cleanup[816]: 0F197103DEF: milter-reject: END-OF-MESSAGE from 248.238-176-91.adsl-dyn.isp.belgacom.be[91.176.238.248]: 4.7.1 Service unavailable - try again later; from=<user@l1-20.ephec-ti.be> to=<user@l1-20.ephec-ti.be> proto=ESMTP helo=<[192.168.129.45]>
2024-08-18T10:36:01.168604+00:00 mail postfix/submissions/smtpd[810]: disconnect from 248.238-176-91.adsl-dyn.isp.belgacom.be[91.176.238.248] ehlo=1 auth=1 mail=1 rcpt=1 data=0/1 commands=4/5
2024-08-18 10:37:19,262 WARN received SIGTERM indicating exit request
2024-08-18 10:37:20,264 WARN stopped: update-check (terminated by SIGTERM)
2024-08-18 10:37:36,709 WARN stopped: mailserver (terminated by SIGTERM)
2024-08-18 10:37:39,717 WARN stopped: cron (terminated by SIGTERM)
2024-08-18 10:37:41,720 WARN stopped: changedetector (terminated by SIGTERM)
2024-08-18 10:37:43+00:00 INFO  start-mailserver.sh: Container was restarted. Skipping setup routines.
2024-08-18 10:37:43+00:00 INFO  start-mailserver.sh: Welcome to docker-mailserver v14.0.0
2024-08-18 10:37:43+00:00 INFO  start-mailserver.sh: Starting daemons
2024-08-18 10:37:44+00:00 INFO  start-mailserver.sh: mail.l1-20.ephec-ti.be is up and running
2024-08-18T10:37:45.020206+00:00 mail postfix/postfix-script[273]: starting the Postfix mail system
2024-08-18T10:37:45.027573+00:00 mail postfix/master[277]: daemon started -- version 3.7.10, configuration /etc/postfix
2024-08-18T10:37:45.398322+00:00 mail amavis[200]: starting. /usr/sbin/amavisd at mail.l1-20.ephec-ti.be amavis-2.13.0 (20230106), Unicode aware, LC_CTYPE="C.UTF-8"
2024-08-18T10:37:45.398355+00:00 mail amavis[200]: perl=5.036000, user=, EUID: 999 (999);  group=(), EGID: 999 999 (999 999)
2024-08-18T10:37:45.413504+00:00 mail amavis[200]: Net::Server: Group Not Defined.  Defaulting to EGID '999 999'
2024-08-18T10:37:45.413535+00:00 mail amavis[200]: Net::Server: User Not Defined.  Defaulting to EUID '999'
2024-08-18T10:37:45.420154+00:00 mail amavis[200]: No ext program for   .zoo, tried: zoo
2024-08-18T10:37:45.420200+00:00 mail amavis[200]: No ext program for   .doc, tried: ripole
2024-08-18T10:37:45.420562+00:00 mail amavis[200]: No ext program for   .zst, tried: unzstd
2024-08-18T10:37:45.420583+00:00 mail amavis[200]: No decoder for       .F
2024-08-18T10:37:45.420591+00:00 mail amavis[200]: No decoder for       .doc
2024-08-18T10:37:45.420614+00:00 mail amavis[200]: No decoder for       .zoo
2024-08-18T10:37:45.420623+00:00 mail amavis[200]: No decoder for       .zst
2024-08-18T10:37:52.858749+00:00 mail postfix/submissions/smtpd[304]: connect from 248.238-176-91.adsl-dyn.isp.belgacom.be[91.176.238.248]
2024-08-18T10:37:52.884144+00:00 mail postfix/submissions/smtpd[304]: Anonymous TLS connection established from 248.238-176-91.adsl-dyn.isp.belgacom.be[91.176.238.248]: TLSv1.3 with cipher TLS_AES_256_GCM_SHA384 (256/256 bits) key-exchange X25519 server-signature ECDSA (prime256v1) server-digest SHA256
2024-08-18T10:37:53.331339+00:00 mail postfix/submissions/smtpd[304]: 50DE5103DF0: client=248.238-176-91.adsl-dyn.isp.belgacom.be[91.176.238.248], sasl_method=PLAIN, sasl_username=user@l1-20.ephec-ti.be
2024-08-18T10:37:53.388119+00:00 mail postfix/sender-cleanup/cleanup[313]: 50DE5103DF0: message-id=<6ad13134-7162-47ed-923d-f75339d9e581@l1-20.ephec-ti.be>
2024-08-18T10:37:53.388141+00:00 mail postfix/sender-cleanup/cleanup[313]: 50DE5103DF0: replace: header MIME-Version: 1.0 from 248.238-176-91.adsl-dyn.isp.belgacom.be[91.176.238.248]; from=<user@l1-20.ephec-ti.be> to=<user@l1-20.ephec-ti.be> proto=ESMTP helo=<[192.168.129.45]>: MIME-Version: 1.0
2024-08-18T10:37:53.405835+00:00 mail opendkim[142]: can't load key from /tmp/docker-mailserver/opendkim/keys/l1-20.ephec-ti.be/mail.private: Permission denied
2024-08-18T10:37:53.406141+00:00 mail opendkim[142]: 50DE5103DF0: error loading key 'mail._domainkey.l1-20.ephec-ti.be'
2024-08-18T10:37:53.406219+00:00 mail postfix/sender-cleanup/cleanup[313]: 50DE5103DF0: milter-reject: END-OF-MESSAGE from 248.238-176-91.adsl-dyn.isp.belgacom.be[91.176.238.248]: 4.7.1 Service unavailable - try again later; from=<user@l1-20.ephec-ti.be> to=<user@l1-20.ephec-ti.be> proto=ESMTP helo=<[192.168.129.45]>
2024-08-18T10:37:53.443244+00:00 mail postfix/submissions/smtpd[304]: disconnect from 248.238-176-91.adsl-dyn.isp.belgacom.be[91.176.238.248] ehlo=1 auth=1 mail=1 rcpt=1 data=0/1 commands=4/5
2024-08-18T10:38:19.424676+00:00 mail postfix/submissions/smtpd[304]: connect from 248.238-176-91.adsl-dyn.isp.belgacom.be[91.176.238.248]
2024-08-18T10:38:19.441447+00:00 mail postfix/submissions/smtpd[304]: Anonymous TLS connection established from 248.238-176-91.adsl-dyn.isp.belgacom.be[91.176.238.248]: TLSv1.3 with cipher TLS_AES_256_GCM_SHA384 (256/256 bits) key-exchange X25519 server-signature ECDSA (prime256v1)
2024-08-18T10:38:19.862987+00:00 mail postfix/submissions/smtpd[304]: D2AA8103DF0: client=248.238-176-91.adsl-dyn.isp.belgacom.be[91.176.238.248], sasl_method=PLAIN, sasl_username=user@l1-20.ephec-ti.be
2024-08-18T10:38:19.894450+00:00 mail postfix/sender-cleanup/cleanup[313]: D2AA8103DF0: message-id=<ec190b3d-a699-4b48-b8e1-14903098e34b@l1-20.ephec-ti.be>
2024-08-18T10:38:19.894484+00:00 mail postfix/sender-cleanup/cleanup[313]: D2AA8103DF0: replace: header MIME-Version: 1.0 from 248.238-176-91.adsl-dyn.isp.belgacom.be[91.176.238.248]; from=<user@l1-20.ephec-ti.be> to=<user@l1-20.ephec-ti.be> proto=ESMTP helo=<[192.168.129.45]>: MIME-Version: 1.0
2024-08-18T10:38:19.919299+00:00 mail opendkim[142]: can't load key from /tmp/docker-mailserver/opendkim/keys/l1-20.ephec-ti.be/mail.private: Permission denied
2024-08-18T10:38:19.919306+00:00 mail opendkim[142]: D2AA8103DF0: error loading key 'mail._domainkey.l1-20.ephec-ti.be'
2024-08-18T10:38:19.919337+00:00 mail postfix/sender-cleanup/cleanup[313]: D2AA8103DF0: milter-reject: END-OF-MESSAGE from 248.238-176-91.adsl-dyn.isp.belgacom.be[91.176.238.248]: 4.7.1 Service unavailable - try again later; from=<user@l1-20.ephec-ti.be> to=<user@l1-20.ephec-ti.be> proto=ESMTP helo=<[192.168.129.45]>
2024-08-18T10:38:19.952847+00:00 mail postfix/submissions/smtpd[304]: disconnect from 248.238-176-91.adsl-dyn.isp.belgacom.be[91.176.238.248] ehlo=1 auth=1 mail=1 rcpt=1 data=0/1 commands=4/5
2024-08-18T10:38:33.554952+00:00 mail postfix/submissions/smtpd[304]: connect from 248.238-176-91.adsl-dyn.isp.belgacom.be[91.176.238.248]
2024-08-18T10:38:33.591880+00:00 mail postfix/submissions/smtpd[304]: Anonymous TLS connection established from 248.238-176-91.adsl-dyn.isp.belgacom.be[91.176.238.248]: TLSv1.3 with cipher TLS_AES_256_GCM_SHA384 (256/256 bits) key-exchange X25519 server-signature ECDSA (prime256v1) server-digest SHA256
2024-08-18T10:38:33.812273+00:00 mail postfix/submissions/smtpd[304]: C647E103DF0: client=248.238-176-91.adsl-dyn.isp.belgacom.be[91.176.238.248], sasl_method=PLAIN, sasl_username=user@l1-20.ephec-ti.be
2024-08-18T10:38:34.072871+00:00 mail postfix/sender-cleanup/cleanup[313]: C647E103DF0: message-id=<056dec88-dd18-49ca-b098-10825ba2c021@l1-20.ephec-ti.be>
2024-08-18T10:38:34.072977+00:00 mail postfix/sender-cleanup/cleanup[313]: C647E103DF0: replace: header MIME-Version: 1.0 from 248.238-176-91.adsl-dyn.isp.belgacom.be[91.176.238.248]; from=<user@l1-20.ephec-ti.be> to=<user@l1-20.ephec-ti.be> proto=ESMTP helo=<[192.168.129.45]>: MIME-Version: 1.0
2024-08-18T10:38:34.074099+00:00 mail opendkim[142]: can't load key from /tmp/docker-mailserver/opendkim/keys/l1-20.ephec-ti.be/mail.private: Permission denied
2024-08-18T10:38:34.074107+00:00 mail opendkim[142]: C647E103DF0: error loading key 'mail._domainkey.l1-20.ephec-ti.be'
2024-08-18T10:38:34.074176+00:00 mail postfix/sender-cleanup/cleanup[313]: C647E103DF0: milter-reject: END-OF-MESSAGE from 248.238-176-91.adsl-dyn.isp.belgacom.be[91.176.238.248]: 4.7.1 Service unavailable - try again later; from=<user@l1-20.ephec-ti.be> to=<user@l1-20.ephec-ti.be> proto=ESMTP helo=<[192.168.129.45]>
2024-08-18T10:38:34.120177+00:00 mail postfix/submissions/smtpd[304]: disconnect from 248.238-176-91.adsl-dyn.isp.belgacom.be[91.176.238.248] ehlo=1 auth=1 mail=1 rcpt=1 data=0/1 commands=4/5
```

</details>

Durant la résolution, une manipulation à amené un nouveau problème, les emails envoyés depuis le domaine l1-20.ephec-ti.be étaient rejetés et donc ne pouvaient être envoyés.

Identification et explication du problème :

Afin de connaitre la clé DKIM, le container devait accéder au fichier mail.private. 
Il a fallut générer cette clé puis la stocker dans un dossier. Ce dossier à du être configuré comme volume du container mailserver.
Durant toute la résolution du problème, mxtoolbox récupérait une signature dkim. Cela indiquait que la signature était bien publiée sur le dns.
Celle-ci n'était pas appliquée aux emails.

<details><summary>Résultat de mxtoolbox</summary>
<br>

![image](https://github.com/user-attachments/assets/4aa1c1ff-7e0e-4522-bb42-01a3df397523)

</details>

## 3. Correction du problème et validation de la solution
Étapes de correction :

En premier lieu, les fichiers KeyTable, TrustedHosts et SigningTable devaient être modifiés afin de comprendre les bons chemins ainsi que les bons domaines, ceux-ci comprenaient une configuration pour user@example.com.
Ensuite, les différents chemins dans les fichiers ainsi que le fichier compose.yaml utilisé afin de créer le container, furent vérifiés. Il fallait s'assurer que les fichiers nécessaires étaient bien montés dans le container. 

<details><summary>Volumes dans compose.yaml</summary>
<br>

```
volumes:
      - ./docker-data/dms/mail-data/:/var/mail/
      - ./docker-data/dms/mail-state/:/var/mail-state/
      - ./docker-data/dms/mail-logs/:/var/log/mail/
      - ./docker-data/dms/config/:/tmp/docker-mailserver/
      - /etc/localtime:/etc/localtime:ro
      - ../letsencrypt:/etc/letsencrypt:ro
```

</details>

Ces fichiers étaient présents dans le container, le bind mount était bien configuré, mais l'erreur de refus d'accès était toujours présente.
Plusieurs essais ont étés réalisés en changeant les autorisations sur les différents fichiers et dossiers dans le container et hors du container mais l'erreur survenait toujours.

<details><summary>Autorisations dans le container</summary>
<br>

```
root@mail:/# ls -l /tmp/docker-mailserver/opendkim/keys/l1-20.ephec-ti.be
total 8
-rw------- 1 root root 1704 Aug 18 07:47 mail.private
-rw------- 1 root root  507 Aug 18 07:47 mail.txt
```

</details>

Finalement, il à été remarqué que le chemin dans le fichier KeyTable avait été mal écrit.

Version initiale : 
`mail._domainkey.l1-20.ephec-ti.be l1-20.ephec-ti.be:mail:/tmp/docker-mailserver/opendkim/keys/l1-20.ephec-ti.be/mail.private`

Version modifiée : 
`mail._domainkey.l1-20.ephec-ti.be l1-20.ephec-ti.be:mail:/etc/opendkim/keys/l1-20.ephec-ti.be/mail.private`

Vérification de la procédure : 

Les emails sont signés avec DKIM, afin de le vérifier, plusieurs mails ont été envoyés au service en ligne dkimvalidator : 
<details><summary>Résultat</summary>
<br>

![image](https://github.com/user-attachments/assets/7965c335-827c-42e0-9665-a88eaada8bdf)

</details>

### Sources

* [10 Reasons why dkim fails](https://dmarcreport.com/blog/10-reasons-why-dkim-fails/)
* [How to Fix ‘Access Denied’ Issue when Sending Email in Outlook?](https://www.cubexsoft.com/blog/how-to-fix-access-denied-issue-when-sending-email-in-outlook/#:~:text=The%20%E2%80%9CPermission%20Denied%E2%80%9D%20issue%20can,the%20email%20from%20the%20mailbox.)
* [Stackoverflow](https://stackoverflow.com/questions/55311951/cant-load-key-in-opendkim-permission-denied)
* [OpenDKIM errors](https://serverfault.com/questions/679271/opendkim-errors)