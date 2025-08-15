


# Ressources:

| Info            | Value                                                         |
|-----------------|---------------------------------------------------------------|
| Lien vers le TP | [EPHEC-LLN](https://epheclln.github.io/admin-II/tps/TP6.html) |
| Accès           | [SSH](ssh://debian@ephec.doussis.be)                          |
| Sécurisation base | [Lien vers le TP3](https://github.com/SaigoNoo/Admin-II/wiki/TP3:-Sécurisation-du-VPS)

# Description

Maintenant que nous avons déployé notre serveur NGINX, il faut prêter attention à l'aspect sécurité !
Il y a plusieurs technologies que l'on peut mettre en place, certaines ont déjà été déployées dans le TP3.
Les principales ici seront:
- HTTPS
- HSTS
- Éventuellement un moyen de chiffrement des données sensibles
- Fichiers .env

# Dans le VPS

## Base de donnée
Comme dit dans le TP3, on utilisera MariaDB sur la stack hôte. La raison ? Je trouve qu'utiliser plusieurs instances de base de données et très peu pratique, autant d'un point de vue "utilisation" des ressources, que redondance. En effet, une base de donnée et censé être unique, centralisée. Dans mes configurations docker-compose, je donnerai accès a cette base de donnée, afin que tout les TP usent de cette DB en commun, ce qui est également pratique si je dois partager des données communes entre environnements docker.

### HTTPS
HTTPs est la combinaison de HTTP et Secured. Il permet à l'aide certificats SSL d'authentifier une connexion, la chiffrer et offre un niveau supérieur de sécurité dans une infrastructures réseau ! NGINX supporte le HTTPS !
En temps normal, on doit utiliser une autorité de certification: Let's Encrypt. Ils ont développé un utilitaire appelé: **Certbot**, qui nous permet de déployer et intégrer facilement un certificat SSL, mais comme ici, nos DNS sont locaux et non déployés sur Internet, on pourra pas en obtenir. Nous allons donc utiliser OpenSSL pour configurer des certificats auto-signés !

### Générer le certificat SSL !
Nous allons dans un premier temps générer des certificats reconnus par une autorité: Let's Encrypt.
Installons d'abord nos pré-requis:

```bash
sudo apt-get install certbot -y
```

Ensuite, lancez cette commande (en vérifiant quel domaine est voulu):
```bash
sudo certbot --webroot certonly -d www.m1-10.doussis.be
```
<img alt="image" src="https://github.com/user-attachments/assets/409c0ff7-095a-4235-ba88-8c53bf07558e" />

Créez via un autre onglet SSH dans www: ``.well-known/acme-challenge/vLFlaQLeKYsWI2C5FhGv0QyK6b5_AP6S8uuFpIxNcn4``

Et insérez y via nano:
``vLFlaQLeKYsWI2C5FhGv0QyK6b5_AP6S8uuFpIxNcn4.uNtQZeUFCv5m5OWwvzukK1kemn9skezRBf0KHsxN1uc``

Dans ce même onglet SSH, allez dans votre config, et utilisez juste le HTTP, soit cette config dans ``nginx/default.conf``:
```nginx
server {
    listen 80;
    server_name www.m1-10.doussis.be;

    # Redirection vers HTTPS
    # return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name www.m1-10.doussis.be;

    root /var/www/html;
    index index.php index.html;

    ssl_certificate /etc/nginx/certs/fullchain.pem;
    ssl_certificate_key /etc/nginx/certs/privkey.pem;

    location / {
        try_files $uri $uri/ /index.php?$args;
    }

    location ~ \.php$ {
        include fastcgi_params;
        fastcgi_pass php:9000;
        fastcgi_index index.php;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
    }
}
```
Le docker-compose.yaml
```yaml
version: '3.9'

services:
  nginx:
    image: nginx:latest
    container_name: nginxdocker
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./www:/var/www/html
      - ./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro
      - /etc/letsencrypt/archive/www.m1-10.doussis.be/fullchain1.pem:/etc/nginx/certs/fullchain.pem:ro
      - /etc/letsencrypt/archive/www.m1-10.doussis.be/privkey1.pem:/etc/nginx/certs/privkey.pem:ro

    depends_on:
      - php

  php:
    image: php:8.3-fpm
    container_name: php
    volumes:
      - ./www:/var/www/html
    command: >
      sh -c "docker-php-ext-install mysqli && php-fpm"

networks:
  default:
    driver: bridge
```
Et enfin tapez: ``sudo docker-compose up -d``

Retournez à nouveau sur le premier onglet SSH et tapez Enter pour lancer la vérification !

<img alt="image" src="https://github.com/user-attachments/assets/63663855-959a-469c-a9f4-4a643560ce25" />

Il ne reste plus qu'a relancer ``sudo docker-compose up -d`` après avoir enlevé le ``#`` de cette ligne:
```bash
# return 301 https://$host$request_uri;
```
Cela forcera NGINX a recharger avec les certificats maintenant existants et rediriger la connexion vers du HTTPS !

<img alt="image" src="https://github.com/user-attachments/assets/4f75bf6a-e185-4ef6-b4ce-350dd75f2d7e" />

### HSTS
HSTS pout HTTP Strict Transport Security, permet de forcer la connexion à virer au HTTPS, même si l'utilisateur veut se connecter en HTTP ! Cela sert à lutter contre les attaques Man On The Middle !

Pour l'appliquer, rien de plus simple, il suffit d'ajouter ceci en valeur de la balise server {} d'une config NGINX (s'applique à chaque config de NGINX)...
```nginx
server {
	add_header Strict-Transport-Security "max-age=63072000; includeSubDomains; preload" always;
}
```
|Clé|Explication|
|-|-|
|add_header|Ajoute le HSTS dans l'en-tête d'un paquet HTTPS|
|Strict-Transport-Security|HSTS, on précise le type d'en-tête qu'on veut employer|
|max-age=63072000|Durée de 2 ans en secondes|
|includeSubDomains|S'applique à tout les sous domaines !|
|always|L'en-tête est appliquée en toute situation, même lors de redirection|

### ENV
C'est pas vraiment une méthode, mais un concept. Au lieu de stocker les logins en clair dans le code, on crée un fichier .env que n'importe quel environnement est capable de lire.
Exemple de fichier .env:
```c
USERNAME = admin
PASWORD = passworddemo
```

### Chiffrement des données
Il est également possible de chiffrer les données, mais cela se fait en général depuis la stack hôte !
Exemple de technologies capable de chiffrer:
- cryptsetup (LUKS)

Nous n'allons pas faire de manipulation par peur d'altérer / corrompre nos fichiers, mais en bref:
1. On installe [cryptsetup](apt://cryptsetup) (``sudo apt-get install cryptsetup``)
2. Formater le disque dur souhaité avec les données (attention risque de suppression de fichiers (``sudo cryptsetup luksFormat /dev/sd[x]``)