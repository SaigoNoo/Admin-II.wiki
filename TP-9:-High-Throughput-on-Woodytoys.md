## 1. Un nouveau service Web pour WoodyToys avec Docker Stack


### Découverte du service Web

##### Expliquez pourquoi l'utilisation de la directive build ne convient pas dans le contexte Docker Swarm.
La directive build ne convient pas dans Docker Swarm parce que Swarm ne construit pas d’images. Il déploie seulement des images déjà prêtes, stockées dans un registre. La construction doit être faite avant, en local ou via un pipeline CI/CD. Swarm utilise ensuite uniquement la directive image pour déployer des services fiables et cohérents.