# Ressources:

| Info            | Value                                                         |
|-----------------|---------------------------------------------------------------|
| Lien vers le TP | [EPHEC-LLN-TP7](https://epheclln.github.io/admin-II/tps/TP7.html) |
| Accès           | [SSH](ssh://debian@ephec.doussis.be)                          |
# Description
Dans ce TP, nous allons créer un serveur Mail (SMTP & IMAP) via Postfix et Dovecot.
# 1. Mise en place du service mail

## 1.1 Configuration au niveau du DNS

Pour la réalisation de ce TP, nous avons apporté quelques modifications dans la zone du TP4.

```
$TTL 86400
@       IN  SOA ns1.m1-10.doussis.be. admin.m1-10.doussis.be. (
            2025061001 ; Serial
            3600       ; Refresh
            1800       ; Retry
            1209600    ; Expire
            86400 )    ; Minimum TTL

        IN  NS  ns1.m1-10.ephec-ti.be.
        IN  A   54.36.181.57

ns1     IN  A   54.36.181.57
mail    IN  A   54.36.181.57
www     IN  CNAME   @
@       IN  MX 10 mail.m1-10.doussis.be.
```

## 1.2. Récupération des fichiers du serveur mail

Fichier compose.yaml après modification:

```yaml
services:

mailserver:

image: ghcr.io/docker-mailserver/docker-mailserver:latest

container_name: mailserver

_# Provide the FQDN of your mail server here (Your DNS MX record should point to this value)_

hostname: mail.m1-10.doussis.be

env_file: mailserver.env

_# More information about the mail-server ports:_

_# https://docker-mailserver.github.io/docker-mailserver/latest/config/security/understanding-the_>

ports:

**-** "25:25"  _# SMTP  (explicit TLS => STARTTLS, Authentication is DISABLED => use port 465/587_>

**-** "143:143"  _# IMAP4 (explicit TLS => STARTTLS)_

**-** "465:465"  _# ESMTP (implicit TLS)_

**-** "587:587"  _# ESMTP (explicit TLS => STARTTLS)_

**-** "993:993"  _# IMAP4 (implicit TLS)_

volumes:

**-** ./docker-data/dms/mail-data/:/var/mail/

**-** ./docker-data/dms/mail-state/:/var/mail-state/

**-** ./docker-data/dms/mail-logs/:/var/log/mail/

**-** ./docker-data/dms/config/:/tmp/docker-mailserver/

**-** /etc/localtime:/etc/localtime:ro

restart: always

stop_grace_period: 1m

_# Uncomment if using `ENABLE_FAIL2BAN=1`:_

_# cap_add:_

_# - NET_ADMIN_

healthcheck:

test: "ss --listening --ipv4 --tcp | grep --silent ':smtp' || exit 1"

timeout: 3s

retries: 0
```

Ligne SSL_TYPE du  fichier mailserver.env après modification:
```
SSL_TYPE=letsencrypt
```

## 1.3.  Certificats TLS

Voici la commande utilisée, ainsi que la réponse correspondante:

```bash
admin2@vps-69a439fb  **~/fichiers_tp/tp7**

**%** sudo docker run --rm -it \

-v "/etc/letsencrypt:/etc/letsencrypt" \

certbot/certbot certonly --manual -d mail.m1-10.doussis.be

  

[sudo] password for admin2:

Saving debug log to /var/log/letsencrypt/letsencrypt.log

Requesting a certificate for mail.m1-10.doussis.be

  

- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -

Create a file containing just this data:

  

NBQk495Be_z6iNO1rZ7pI4YTF979D4OKKIn9Nw0E7M0.uNtQZeUFCv5m5OWwvzukK1kemn9skezRBf0KHsxN1uc

  

And make it available on your web server at this URL:

  

http://mail.m1-10.doussis.be/.well-known/acme-challenge/NBQk495Be_z6iNO1rZ7pI4YTF979D4OKKIn9Nw0E7M0

  

- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -

Press Enter to Continue

  

Successfully received certificate.

Certificate is saved at: /etc/letsencrypt/live/mail.m1-10.doussis.be/fullchain.pem

Key is saved at: /etc/letsencrypt/live/mail.m1-10.doussis.be/privkey.pem

This certificate expires on 2025-11-19.

These files will be updated when the certificate renews.

  

**NEXT STEPS:**

- This certificate will not be renewed automatically. Autorenewal of --manual certificates requires the use of an authentication hook script (--manual-auth-hook) but one was not provided. To renew this certificate, repeat this same certbot command before the certificate's expiry date.

  

- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -

If you like Certbot, please consider supporting our work by:

* Donating to ISRG / Let's Encrypt: https://letsencrypt.org/donate

* Donating to EFF:  https://eff.org/donate-le

- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
```

## 1.4. Démarrage et test du serveur

Après avoir démarré le serveur avec la commande:
```bash
docker compose up -d
```
on crée une adresse mail: admin2@m1-10.doussis.be
avec la commande:
```bash
docker exec -ti 57da74c2be00 setup email add admin2@m1-10.doussis.be
```

On crée également un alias pour l'adresse postmaster via la commande:
```bash
docker exec -ti 57da74c2be00 setup alias add postmaster@m1-10.doussis.be admin2@m1-10.doussis.be
```

Après configuration sur le logiciel Thunderbird, il est désormais possible d'envoyer et de recevoir des e-mails, comme illustré ci-dessous:

<img width="442" height="290" alt="Capture d’écran 2025-08-21 à 18 11 55" src="https://github.com/user-attachments/assets/33bd03c2-1d11-49db-8737-6be7545f39cd" />
<img width="367" height="370" alt="Capture d’écran 2025-08-21 à 18 12 21" src="https://github.com/user-attachments/assets/5f766223-2623-4b5d-95d7-f9edfc399907" />

-Comment sont gérés les utilisateurs ?
Par défaut Docker Mailserver gère les utilisateurs dans des fichiers de configuration dans le dossier /tmp/docker-mailserver (volume config monté sur hôte). Pas d’utilisateurs Unix classiques ni DB, mais gestion via fichiers (postfix-users.cf, etc).

-Quel format de mailbox est utilisé ?
Le format typique est Maildir, c’est-à-dire un dossier par boîte aux lettres avec des fichiers par mail.



# 2. Sécurisation du service mail

Nous allons travailler la sécurisation du service mail selon deux axes :

-   le chiffrement
-   la lutte contre le spam via l’authentification du domaine et l’utilisation de filtre anti-spam

## 2.1. Analyse du chiffrement TLS

Après avoir démarré une capture Wireshark sur un poste client avant d’envoyer un message depuis un compte de votre domaine, puis de le recevoir, on constate:

-   Pour l’envoi, quel est le numéro de port utilisé? S’agit-il de TLS implicite ou explicite (voir STARTTLS) ? 
Port 587, TLS explicite.
-   Même question pour la réception.
Port 993, TLS implicite.

## 2.2. Authentification du domaine 

### 2.2.1. L’alignement des records MX-PTR-A

TBW

### 2.2.2. SPF

On ajoute dans le fichier de zone la ligne suivante:
```
m1.doussis.be. IN TXT "v=spf1 mx -all"
```

### 2.2.3. DKIM

Après l'exécution de cette commande:
```bash
sudo docker exec -it 57da74c2be00 setup config dkim
```

le contenu du fichier mail.txt est le suivant:

```
mail._domainkey.m1-10.doussis.be  IN	TXT	( "v=DKIM1; h=sha256; k=rsa; "
	  "p=MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEApYXDs+rZdpvDA+wDLABKMNIDOdV4cdL+2fNxcaAmxfuNvAqsnY4FVXQCErxrSYsamfvQ9t6Eevqs0jj/mZQt8B5hNJXdL1+qJxK8aa8VWAn7eTEoHZB/fqtlwfSgkltgXfM+1ePlUQtOo4TeBz9305eHa1HJr0la30kLlXll1Fu+3oV8s+y+bGgIiGwfeFl8HRPFJOCbzCqxcF"
	  "U8MiRDHIAv7PWUIrakTPirYH7LWTuqJqfFp3bfmAK6LADvnl+leQZuRKPDhx2nTGgRvrdSdxN5BxYu//UiDYlX/8azyEPQLaq6hpiQgCTQeLZdc5irdFU/iF4znn3/M7gVNEXbrwIDAQAB" )  ; ----- DKIM key mail for m1-10.doussis.be
```

On peut ensuite placer ce Resource Record dans notre fichier de zone.

### 2.2.4. DMARC

Grâce à l'outil [DMARC GUIDE](https://dmarcguide.globalcyberalliance.org/dmarc), nous obtenons la ligne suivante, que nous pouvons ajouter à notre fichier de zone:
```
_dmarc.. IN TXT "v=DMARC1; p=none; rua=mailto:; ruf=mailto:; sp=none; ri=86400"
```

- Comment optimiser le score SpamAssassin?
En authentifiant bien l'email (SPF, DKIM, DMARC), avec un contenu propre, équilibré et sans éléments suspects, on obtiendra un score SpamAssassin bas.

## 2.3. Filtrage du spam

Le mail suspect envoyé à notre domaine est analysé et traité comme n’importe quel spam par SpamAssassin, ce qui peut entraîner sa mise en quarantaine, son marquage, ou son rejet