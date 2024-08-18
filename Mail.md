# Sécurisation du service mail

## Vidéo de présentation 

<details><summary>Vidéo</summary>
<br>

https://github.com/user-attachments/assets/574706bf-b196-42b4-87f6-7c4242bfb2df

</details>

### 1. Ajout du MX dans la zone DNS
L'ajout d'un enregistrement MX dans la zone DNS permet de spécifier quel serveur est responsable de la réception des emails pour votre domaine. L'exemple ci-dessous montre l'ajout de l'enregistrement MX pour le serveur mail mail.l1-20.ephec-ti.be.
```
; Mail Server
@   IN  MX 10  mail.l1-20.ephec-ti.be.
```

Une fois cet enregistrement ajouté, il est important de vérifier que le DNS est correctement configuré pour que les emails soient correctement routés vers le serveur mail.

<details>
<br>

![image](https://github.com/user-attachments/assets/c1d6c1af-883b-4c3a-94c8-f3729da126b5)

</details>

### 2. Vérification avec MXToolbox
MXToolbox est un outil en ligne qui permet de vérifier la configuration de votre serveur mail et de s'assurer qu'il respecte les bonnes pratiques. 

<details>
<br>

![image](https://github.com/user-attachments/assets/f99e2602-c934-4fb6-bd9c-653fe25ae771)

</details>

### 3. Configuration du SPF
Le SPF (Sender Policy Framework) permet de spécifier quelles adresses IP sont autorisées à envoyer des emails pour votre domaine. Cela aide à prévenir l'usurpation d'identité par des tiers malveillants. Une fois le record SPF configuré, il est important de le vérifier avec un outil comme "SPF Record Lookup" pour s'assurer qu'il est correct.

<details>
<br>

![image](https://github.com/user-attachments/assets/36bea152-6306-444a-a1d0-ffc6167f3867)

</details>

### 4. Test d'envoi d'email
Tester l'envoi d'email est crucial pour vérifier que le serveur mail fonctionne correctement et que les emails peuvent être envoyés et reçus sans problème. Cela inclut les emails envoyés au sein du domaine, ainsi que ceux envoyés vers l'extérieur.

<details>
<br>

![image](https://github.com/user-attachments/assets/825accec-eaad-46ed-89d6-90c3c8d2f7fb)

</details>

### 5. Vérification DKIM
DKIM (DomainKeys Identified Mail) est un mécanisme de signature des emails qui permet de garantir qu'un email provient bien du domaine expéditeur et qu'il n'a pas été modifié en transit. Une fois la configuration DKIM en place, il est important de vérifier que les emails sont bien signés et que la clé publique DKIM est accessible via le DNS.

<details>
<br>

![image](https://github.com/user-attachments/assets/08e14254-a9b8-4281-a9df-b4b3f199be3a)

</details>

### 6. Configuration et vérification DMARC
DMARC (Domain-based Message Authentication, Reporting & Conformance) permet de définir une politique pour les emails non conformes aux règles SPF et DKIM. Il spécifie comment traiter les emails qui échouent aux vérifications SPF ou DKIM (par exemple, les rejeter ou les marquer comme spam). Après avoir configuré DMARC, il est important de vérifier que la politique est correctement mise en place en utilisant un outil comme "DMARC Lookup".

<details>
<br>

![image](https://github.com/user-attachments/assets/4a5a55f7-0636-4add-aa27-2997c5194f4c)

</details>

### 7. Vérification de la signature DKIM dans les emails envoyés

<details>
<br>

![image](https://github.com/user-attachments/assets/50474aaa-52b8-4e82-ba42-915da4aa0916)

</details>

### 8. Filtrage du spam avec SpamAssassin

<details>
<br>

![image](https://github.com/user-attachments/assets/508d7372-a3fb-41aa-a338-e0d2e55f074a)

</details>
