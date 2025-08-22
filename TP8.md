# Ressources:
<img width="1185" height="178" alt="image" src="https://github.com/user-attachments/assets/bea20e4d-aed2-4aba-9fff-d2de14b32aa0" />

| Info            | Value                                                         |
|-----------------|---------------------------------------------------------------|
| Lien vers le TP | [EPHEC-LLN](https://epheclln.github.io/admin-II/tps/TP8.html) |
| Accès           | [SSH](ssh://debian@ephec.doussis.be)                          |

# Description

Docker Swarm est un utilitaire (avant l'arrivée de Kubernutes par Canoncial), qui sert à orechestrer le fonctionnement, et coordination de plusieurs dockers entre eux.
Plus en détail, vos dockers agiront comme si ils ne faisaient qu'un !

## Comment ça fonctionne

Alors, quelques termes techniques:
|Mot|Définition|
|-|-|
|Host|Machine éxécutante un ou plusieurs Dockers|
|Node|Noeud enfant qui gère un docker en mode manager ou worker|
|Service|Il s'agit d'une application en cours, une API, n'importe quoi qui apporte un résultat |
|Manager|Noeud responsable de la gestion des containers, de leur suppression, planification des tâches...|
|Worker|Responsable de l'éxécution d'un docker|
|Task|Instance d'une execution pour un noeud|

# Commencons par un container simple
Partons de notre TP5, pour davantage de facilité !

## Adaptons nos compose.yaml à Swarm
Il faut savoir que si Docker et Docker Swarm sont conçus pour fonctionner ensemble, la syntaxe entre les 2 comporte quelques particularités:
- **container_name**: Pas compatible
- **Si autres a préciser...**
<u>Nouvelle version compatible:</u>
```yaml
version: '3.9'

services:
  nginx:
    image: nginx:latest
    ports:
      - "8080:80"
    volumes:
      - www-data:/var/www/html
      - ./default.conf:/etc/nginx/conf.d/default.conf:ro
    networks:
      - webnet
    deploy:
      replicas: 1
      restart_policy:
        condition: on-failure

  php:
    image: php:8.3-fpm
    volumes:
      - www-data:/var/www/html
    command: >
      sh -c "docker-php-ext-install mysqli && php-fpm"
    networks:
      - webnet
    deploy:
      replicas: 1
      restart_policy:
        condition: on-failure

volumes:
  www-data:

networks:
  webnet:
```
> N'oubliez pas de vous connecter à Dockerhub avec ``docker login``

# Swarm
## Adapter le TP
Nous n'aurons pas besoin de tout. 
Créez dans **./www/index.html**:
```html
<html>
        <body>
                <h1>Coucou on dirait NGINX fonctionne !</h1>
                <details>
                    <summary>AH OUI !!!!</summary>
                    C'est bien le TP8
                </details>
        </body>
</html>
```
Puis créer localement votre image.
```bash
docker commit <nginx_id> <nginx_name>:<version>
docker commit <php_id> <php_name>:<version>
docker save -o <name.tar> <nginx_name>:<version>
docker save -o <name.tar> <php_name>:<version>
```
Une fois cela fait, vous avez des images pour le TP8. Il vous suffit de copier ces images sur un autre VPS afin de le configurer avec Swarm.

> Vous avez plusieurs moyen de copier vos fichiers, clé USB en faisant un ``fdisk -l``et ``mount``, soit via votre ordinateur personnel, utiliser un client SFTP (Fillezilla)...

## Initialiser Docker Swarm
En effet pour débuter avec Swarm, vous devrez initialiser Swarm afin que ce dernier soit actif.
 ```bash
 docker swarm init
 docker stack deploy -c <yaml_file> <servicename>
 ```
 <img alt="image" src="https://github.com/user-attachments/assets/3c7efdd7-71e6-47ec-954d-cbb671cbed47"/>

 Vous pouvez vérifier l'existence de notre stack avec:
 ```bash
 docker stack ps <name>
 ```
 ```bash
ID             NAME              IMAGE          NODE           DESIRED STATE   CURRENT STATE            ERROR                       PORTS
uzul87vpymqo   tp8_nginx.1       nginx:latest   vps-69a439fb   Running         Running 35 seconds ago                               
ivr4tpnv6ngu    \_ tp8_nginx.1   nginx:latest   vps-69a439fb   Shutdown        Failed 42 seconds ago    "task: non-zero exit (1)"   
u1yjc2fjlwp8   tp8_php.1         php:8.3-fpm    vps-69a439fb   Running         Running 43 seconds ago                               
```