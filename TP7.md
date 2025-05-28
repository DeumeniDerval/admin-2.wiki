# TP7 : Sécurisation du service mail

Noms des auteurs : Jérémie MUCHEMBLED

# Introduction

# Environnement de travail et organisation

Documentez brièvement la répartition de vos services sur les différents VPS, et notamment le service mail.  
 
# 1.  Mise en place du service mail


On commence par choisir un FQDN pour notre serveur mail : mail.l1-5.ephec-ti.be. On rajoute un RR MX et un RR A appropriés :

```
@ IN MX 10 mail.l1-5.ephec-ti.be.
mail.l1-5.ephec-ti.be. IN A 54.36.181.37
```

Ainsi qu'un RR PTR :

```
37.181.36.54.in-addr.arpa. IN PTR mail.l1-5.ephec-ti.be.
```

Ensuite on télécharge les fichiers de configuration pour le serveur mail et son conteneur Docker :

![Capture d_écran 2025-05-18 044110](https://github.com/user-attachments/assets/2c76def6-a684-4f1e-a1d7-608231809add)

On renseigne le FQDN dans le docker compose :

```
hostname: mail.l1-5.ephec-ti.be
```

Et on indique au serveur dans son .env que notre certificat SSL provient de Let'sEncrypt :

```
SSL_TYPE=letsencrypt
```

Et on donne au serveur mail l'accès à notre certificat de zone :

```
- /etc/letsencrypt:/etc/letsencrypt:ro
```

Une fois tout ça fait, on compose up. Le serveur nous demande de configurer une adresse :

![Capture d_écran 2025-05-18 050701](https://github.com/user-attachments/assets/d1a59c33-da29-4d46-9317-7a546500b426)

On rentre dans le conteneur et on en ajoute une, qu'on mettra en alias de l'adresse postmaster :

![Capture d_écran 2025-05-18 053715](https://github.com/user-attachments/assets/f0a57e4f-c0a3-4e51-9da7-43ace9f8e771)


A ce stade, le serveur est prêt et on peut se connecter sur un client mail :

![Capture d_écran 2025-05-18 053154](https://github.com/user-attachments/assets/a8e09d89-c97b-490a-9b24-50c3ec574059)

Puisque les serveur n'est pour l'instant pas authentifié, les fournisseurs majeurs comme Google nous refusent la réception de mails :

![Capture d’écran (538)](https://github.com/user-attachments/assets/37d1d2bf-88ad-4842-b6ac-e169308aea5d)

Toutefois, l'envoi vers notre serveur mail fonctionne :

![Capture d’écran (539)](https://github.com/user-attachments/assets/9ca43249-7237-435c-8301-ee5c3f7367c7)

Ainsi qu'entre deux adresses de notre serveur :

![Capture d_écran 2025-05-18 140426](https://github.com/user-attachments/assets/cea853c7-827f-4800-aea4-9ac1d3055061)

MxToolbox nous confirme que le serveur est accessible :

![Capture d_écran 2025-05-18 054646](https://github.com/user-attachments/assets/30f45cd7-8b3e-4dd3-b1df-01dcfaac5af9)

### Réponses aux questions

1. Comment sont gérés les utilisateurs?  Via les utilisateurs Unix, un fichier, une DB? 
Les utilisateur sont gérés avec le script `setup` fourni dans l'image du serveur. Les données fournies au script sont ensuite rangées dans des fichiers de configuration :

![Capture d_écran 2025-05-18 141124](https://github.com/user-attachments/assets/730592dc-52b2-4731-a9a2-22f60a43639c)
![Capture d_écran 2025-05-18 141110](https://github.com/user-attachments/assets/814cdcca-fdec-4f3b-9c5c-19b59d616ca2)


2. Quel est le format de mailbox utilisé?
C'est une boite IMAP


# 2. Sécurisation du service mail


## 2.1. Analyse du chiffrement TLS


On peut voir les ports du serveur mail dans le docker-compose :

```
ports:
  - "25:25"    # SMTP  (explicit TLS => STARTTLS, Authentication is DISABLED => use port 465/587 instead)
  - "143:143"  # IMAP4 (explicit TLS => STARTTLS)
  - "465:465"  # ESMTP (implicit TLS)
  - "587:587"  # ESMTP (explicit TLS => STARTTLS)
  - "993:993"  # IMAP4 (implicit TLS)
```

On peut voir qu'ils supportent tous le chiffrement, soit explicite ou implicite. Le port 25 n'est pas authentifié.

On effectue une capture Wireshark au moment d'un transfert de mail.

Pour l'envoi, le port 465 est utilisé : TLS implicite. On voit la handshake TLS directment, sans commande STARTTLS :

![Capture d_écran 2025-05-18 150325](https://github.com/user-attachments/assets/6be8f7b3-83c7-4aef-a39a-02c7a336e385)
 
Pour la réception, le port 993 est utilisé : TLS implicite encore une fois. :

![Capture d_écran 2025-05-18 151035](https://github.com/user-attachments/assets/3a917ff1-7039-44da-9bcf-4e5bbecb92e0)


## 2.2.  Authentification du domaine 

### 2.2.1. L'alignement des records MX-PTR-A 

On retourne sur MXToolbox :

![Capture d_écran 2025-05-18 153052](https://github.com/user-attachments/assets/6e8693fb-7caa-484d-8ac3-3900ffd16353)
![Capture d_écran 2025-05-18 153013](https://github.com/user-attachments/assets/8a26f12a-25bb-4798-b046-5241167f7715)

Les deux RRs sont biens symétriques, et correspondent au RR MX précédent.

### 2.2.2. SPF

On ajoute le RR :

```
@ IN TXT "v=spf1 mx -all"
```

Validé par MXToolbox :

![Capture d_écran 2025-05-18 154856](https://github.com/user-attachments/assets/dc70b6da-b79f-46d0-81a8-39ea7d7cbccd)

Dorénavant, si on envoit un mail vers une adresse externe, on ne reçoit plus de mail de refus, et le mail arrive (dans les spams par contre).

### 2.2.3. DKIM

On génère la clé avec la commande :

![Capture d_écran 2025-05-18 160513](https://github.com/user-attachments/assets/52995275-846b-4932-8ef1-2736e309194d)

Puis on rajoute le RR :

![Capture d_écran 2025-05-18 161144](https://github.com/user-attachments/assets/fa1b18b9-5c89-4270-add8-ec9bd298bbf8)

Validation externe par MXToolbox encore une fois :

![Capture d_écran 2025-05-18 165108](https://github.com/user-attachments/assets/35a10742-1a5b-4305-959f-56fc2ec45e05)

DKIM Validator trouve bien une signature valide dans l'en-tête des mails :

![Capture d_écran 2025-05-18 170408](https://github.com/user-attachments/assets/6a959836-6ab6-4e6d-b0ed-ff880084b889)
![Capture d_écran 2025-05-18 170619](https://github.com/user-attachments/assets/cc8fe8cc-2629-4a19-8c29-b4ec0f64bfbd)

### 2.2.4. DMARC


On selectione notre configuration sur DMARCGuide et on place le RR sur le DNS :

```
_dmarc.l1-5.ephec-ti.be. IN TXT "v=DMARC1; p=quarantine; rua=mailto:jeremie@l1-5.ephec-ti.be; ruf=mailto:jeremie@l1-5.ephec-ti.be; sp=quarantine; fo=1; ri=86400"
```

Confirmé par MXToolbox :

![Capture d_écran 2025-05-18 171615](https://github.com/user-attachments/assets/399b3fdc-b4aa-40e3-82f6-f1db57bc462c)


On obtient un score SpamAssassin de 0.208 :

![Capture d_écran 2025-05-18 172213](https://github.com/user-attachments/assets/277c3715-7f7f-45f6-9577-a919d9c17f18)

## 2.3. Filtrage du spam

On active SpamAssassin dans le fichier de configuration :

```
ENABLE_SPAMASSASSIN=1
```

A la réception d'un E-Mail valide, on ne voit rien :

![Capture d_écran 2025-05-19 091028](https://github.com/user-attachments/assets/ff41da4e-1a27-4e79-9276-241380767be6)


A la réception d'un E-mail suspect en revanche, le mail finit dans les spams, on voit les en tetes :

![Capture d_écran 2025-05-19 091201](https://github.com/user-attachments/assets/846c2457-7a59-4af0-a9a7-4e4795b0ebaf)
![Capture d_écran 2025-05-19 091221](https://github.com/user-attachments/assets/b2b37a83-2c1f-48c2-a049-fd174845bee5)