## 1. Un nouveau service Web pour WoodyToys avec Docker Stack


### Découverte du service Web

#### Expliquez pourquoi l'utilisation de la directive build ne convient pas dans le contexte Docker Swarm.
La directive build ne convient pas dans Docker Swarm parce que Swarm ne construit pas d’images. Il déploie seulement des images déjà prêtes, stockées dans un registre. La construction doit être faite avant. Swarm utilise ensuite uniquement la directive image pour déployer des services fiables et cohérents.

#### Documentez sur votre Wiki les flux de données présents, en vous basant sur un schéma commenté.
<img width="981" height="571" alt="image" src="https://github.com/user-attachments/assets/e864eeec-9031-4c34-a867-c5187b04f301" />


