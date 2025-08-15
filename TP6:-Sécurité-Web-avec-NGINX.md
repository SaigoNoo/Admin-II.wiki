

<img width="859" height="784" alt="image" src="https://github.com/user-attachments/assets/4f75bf6a-e185-4ef6-b4ce-350dd75f2d7e" />

# Ressources:

| Info            | Value                                                         |
|-----------------|---------------------------------------------------------------|
| Lien vers le TP | [EPHEC-LLN](https://epheclln.github.io/admin-II/tps/TP6.html) |
| Accès           | [SSH](ssh://debian@ephec.doussis.be)                          |
| Sécurisation base | [Lien vers le TP3](https://github.com/SaigoNoo/Admin-II/wiki/TP3:-Sécurisation-du-VPS)
<img width="1349" height="359" alt="image" src="https://github.com/user-attachments/assets/409c0ff7-095a-4235-ba88-8c53bf07558e" />

# Description
<img width="1175" height="346" alt="image" src="https://github.com/user-attachments/assets/63663855-959a-469c-a9f4-4a643560ce25" />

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

Script pour générer le certificat SSL !
```bash
#!/bin/sh

CERT_PATH="/etc/nginx/certs/selfsigned.crt"
KEY_PATH="/etc/nginx/certs/selfsigned.key"
DOMAIN=${1:-localhost}  # si pas d'argument, fallback sur localhost

if [ ! -f "$CERT_PATH" ] || [ ! -f "$KEY_PATH" ]; then
  echo "🔐 Génération du certificat SSL auto-signé pour $DOMAIN..."
  openssl req -x509 -nodes -days 365 \
    -newkey rsa:2048 \
    -keyout "$KEY_PATH" \
    -out "$CERT_PATH" \
    -subj "/CN=$DOMAIN"
else
  echo "✅ Certificats déjà présents, rien à faire."
fi

# Lance nginx ensuite
nginx -g "daemon off;"
```

Le fichier default.conf
```nginx
server {
    listen 80;
    server_name localhost;
    return 301 https://$host:4433$request_uri;
}

server {
    listen 443 ssl;
    server_name localhost;

    ssl_certificate /etc/nginx/certs/selfsigned.crt;
    ssl_certificate_key /etc/nginx/certs/selfsigned.key;

    root /var/www/html;
    index index.php index.html;

    location / {
        try_files $uri $uri/ =404;
    }

    location ~ \.php$ {
        include fastcgi_params;
        fastcgi_pass php:9000;
        fastcgi_index index.php;
        fastcgi_param SCRIPT_FILENAME /var/www/html$fastcgi_script_name;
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
      - ./nginx/certs:/etc/nginx/certs
      - ./scripts/generate-cert.sh:/docker-entrypoint.d/generate-cert.sh
    depends_on:
      - php
    entrypoint: /docker-entrypoint.d/generate-cert.sh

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
Et il reste plus qu'à exécuter ceci:
```bash
chmod +x scripts/generate-cert.sh
docker compose up --build
```
Normalement on aura ceci:
```bash
debian@vps-69a439fb:~/tp/tp6$ docker compose up --build 
WARN[0000] /home/debian/tp/tp6/docker-compose.yaml: the attribute `version` is obsolete, it will be ignored, please remove it to avoid potential confusion 
[+] Running 3/3  
  ✔ Network tp6_default Created  0.1s 
  ✔ Container php Created  0.1s 
  ✔ Container nginxdocker Created  0.0s 
Attaching to nginxdocker, php 
nginxdocker  | 🔐 Génération du certificat SSL auto-signé pour localhost... 
nginxdocker  | ..+.......+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++*......+...............+...+...+...+.+..............+.+...+...+...+...............+......+...+......+..+..........+........+.+...+...+..+.+......+......+.....+....+++++++++++++++
++++++++++++++++++++++++++++++++++++++++++++++++++*.....+..+....+........+.......+.....+......+.......+..+...+..........+......+......+...+...+........+.........+......+.......+..+.+.....+......................+...+...........+..........+..............+.+......+......
...+...+......+..............+.+..+....+...+...+..+...+...+......+.+.....+............+.+......+...+.....+......................+......+..+...............+......+.+.....+.+.....+....+......+.....+.......+...+..+.+..............+......+....+......+.........+..+...+....
...+.........+..+..........+.....+...+....+..+.+............+..+.............+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++ 
nginxdocker  | ..+.........+......+....+.....+.............+..+.+.....+....+...+.....+...+...+..........+..+...+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++*...+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++*.......+............+.
........+................+...+...........+....+............+...+......+.....+.+......+..+.+.....+.+.....+....+...........+......+.........+..........+......+.....+.............+...........+......+...+....+........+....+......+..+......+.......+...............+........
+.+......+.....+...+.......+...+.........+.....+.+..+...+.........+......+....+..+...+.......+........+.............+.....+...+.+.........+..+.......+......+..+....+...+..+...+.............+..+.+...........+..........+.....+.+..............+.+........+......+.+.......
.+....+...+...+...............+..+....+...............+.....+...+......+.+.........+..+...+.+...+..+.........+....+...........+....+.....+............+....+.........+...+..+......+....+..+....+.....+......+...+...+...+.+......+..+.......+...+......+..+...............+
....+.....+...+...+.......+.....+................+......+...........+.......+........+...+.+.........+.....+..........+...............+..+....+...............+...+..+.+.........+........+..........+...........+......+.+.....+...+.......+..+...+.......+++++++++++++++++
++++++++++++++++++++++++++++++++++++++++++++++++ 
nginxdocker  | ----- 
nginxdocker  | 2025/06/09 21:03:42 [notice] 8#8: using the "epoll" event method 
nginxdocker  | 2025/06/09 21:03:42 [notice] 8#8: nginx/1.27.5 
nginxdocker  | 2025/06/09 21:03:42 [notice] 8#8: built by gcc 12.2.0 (Debian 12.2.0-14) 
nginxdocker  | 2025/06/09 21:03:42 [notice] 8#8: OS: Linux 6.1.0-35-cloud-amd64 
nginxdocker  | 2025/06/09 21:03:42 [notice] 8#8: getrlimit(RLIMIT_NOFILE): 1048576:1048576 
nginxdocker  | 2025/06/09 21:03:42 [notice] 8#8: start worker processes 
nginxdocker  | 2025/06/09 21:03:42 [notice] 8#8: start worker process 9 
php          | Configuring for:
```
Si on tape: https://localhost:4433

![image](https://github.com/user-attachments/assets/749a513c-a666-4d67-b86f-9e46c444d7ac)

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