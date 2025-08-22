# Ressources:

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
docker commit <app_id> <name>:<version>
docker save -o <app.tar> <name>:<version>
```
Une fois cela fait, vous avez des images pour le TP8. Il vous suffit de copier ces images sur un autre VPS afin de le configurer avec Swarm.

> Vous avez plusieurs moyen de copier vos fichiers, clé USB en faisant un ``fdisk -l``et ``mount``, soit via votre ordinateur personnel, utiliser un client SFTP (Fillezilla)...

Et enfin vous les loadez comme ceci sur l'autre VPS:
```bash
docker load -i <file.tar>
```

## Initialiser Docker Swarm
### Manager
En effet pour débuter avec Swarm, vous devrez initialiser Swarm afin que ce dernier soit actif. Il faut également décider qui sera manager et worker. Ici le VPS de l'EPHEC sera Manager.

 ```bash
docker swarm init --advertise-addr 54.36.181.57
 ```
 <img alt="image" src="https://github.com/user-attachments/assets/3c7efdd7-71e6-47ec-954d-cbb671cbed47"/>
 Une commande vous sera retournée a la fin de l'éxécution, elle permettra de connecter vos Workers aux managers...

 ### Worker
 Maintenant on va définir les containers qui seront considérés comme travailleurs, c'est eux qui vont faire fonctionner nos instances, commandés par les managers.
 Connectez-vous via la commande fournie par le manager.

 ```bash
 docker swarm join --token <token> IP:PORT
 ```

 Vous pouvez vérifier la liaison via:
 ```bash
 docker node ls
 ```
 <img alt="image" src="https://github.com/user-attachments/assets/bea20e4d-aed2-4aba-9fff-d2de14b32aa0" />

 # Déployer le service sur le VPS secondaire
 Il est grand temps de déployer et mettre en fonction nos services. On va d'abord checker que nos images ont bien été chargées:
 ```bash
 plex@saigonoo-server:~$ sudo docker images
REPOSITORY                                    TAG       IMAGE ID       CREATED             SIZE
php                                           8         28e112e138f1   About an hour ago   495MB
nginx                                         8         9d2da3810e94   About an hour ago   192MB
ghcr.io/gethomepage/homepage                  latest    dbdd46ad96d8   9 months ago        178MB
mongo                                         4.4       d896c071ac69   17 months ago       427MB
organizr/organizr                             latest    339c43a24885   20 months ago       71.6MB
hello-world                                   latest    d2c94e258dcb   2 years ago         13.3kB
registry.rocket.chat/rocketchat/rocket.chat   5.0.4     756888235a7a   3 years ago         1.17GB
 ```
 > Ne prenez en compte que php et nginx, les autres images sont des déploiements personnels, vous ne les aurez pas sur vos VPS !
 
 Maintenant, commencons par réecrire notre docker-compose.yaml (les fichiers www/index.html, default.conf etc sont déjà dans l'image)
 ```yaml
 version: '3.9'

services:
  nginx:
    image: nginx:8
    ports: 
      - "8090:80"
    networks: 
      - webnet
    deploy:    
      replicas: 1
      restart_policy:
        condition: on-failure
    depends_on:  
      - php  

  php:
    image: php:8        # ton image commit  e avec PHP
    networks:
      - webnet
    command: >
      sh -c "docker-php-ext-install mysqli && php-fpm"
    deploy:
      replicas: 1
      restart_policy:
        condition: on-failure

networks:
  webnet:
```
Déployons nos configs
```bash
sudo docker stack deploy -c docker-compose.yaml <service_name>
```
Voici nos services:
```bash
ID             NAME        MODE         REPLICAS   IMAGE     PORTS
ccnq2zqeudqt   tp8_nginx   replicated   0/1        nginx:8   *:8090->80/tcp
z1qb48ikdtjc   tp8_php     replicated   0/1        php:8     
```
