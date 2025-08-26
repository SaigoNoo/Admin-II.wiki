
## 1. Un nouveau service Web pour WoodyToys avec Docker Stack


### Découverte du service Web

#### Expliquez pourquoi l'utilisation de la directive build ne convient pas dans le contexte Docker Swarm.
La directive build ne convient pas dans Docker Swarm parce que Swarm ne construit pas d’images. Il déploie seulement des images déjà prêtes, stockées dans un registre. La construction doit être faite avant. Swarm utilise ensuite uniquement la directive image pour déployer des services fiables et cohérents.

#### Documentez sur votre Wiki les flux de données présents, en vous basant sur un schéma commenté.
<img width="981" height="571" alt="image" src="https://github.com/user-attachments/assets/e864eeec-9031-4c34-a867-c5187b04f301" />

Chaque bloc du schéma représente un conteneur Docker qui lance un service. Les noms des services sont les mêmes dans le schéma et dans le fichier docker-compose.
- Reverse proxy (nginx) : c’est le point d’entrée des utilisateurs. Il reçoit toutes les requêtes.

- Frontend (nginx) : il sert les fichiers statiques (la partie visible par l’utilisateur, comme le site web).

- API (Flask) : elle traite les requêtes côté serveur et peut interroger la base de données.

- Base de données (MySQL) : elle stocke et fournit les informations.

Le reverse proxy décide où envoyer chaque requête :

- si c’est un fichier statique, il redirige vers le frontend,

- si c’est une requête applicative, il redirige vers l’API, et l’API communique alors avec MySQL si nécessaire.


### Déploiement Swarm  
Exemple d’extrait `stack.yml` pour le reverse proxy :

```yaml
services:
  reverse:
    image: doussis/woody_rp:latest
    ports:
      - "80:8080"
    deploy:
      replicas: 2
      restart_policy:
        condition: on-failure
    depends_on:
      - front
      - api
```

Déploiement:
```bash
docker stack deploy -c stack.yml woodytoys
```


### Mesures initiales (1 réplique/service)

| **Endpoint**               | **Temps observé** |
|----------------------------|--------------------|
| `POST /api/heavy`          | 4,98 s           |
| `GET /api/products/last`   | 18,40 s          |
| `POST /api/createOrder`    | 6,20 s           |
| `GET /api/statusOrder`     | 0,09 s           |
| `GET /api/ping`            | 0,007 s          |
| **Front-end (HTML)**       | 0,004 s          |

**Test de charge (5 requêtes concurrentes)**  
- Temps total observé : **≈ 20 s**  
- Comportement : **réponses quasi séquentielles**, preuve d'une parallélisation limitée.

### Augmentation du nombre de réplicas

#### Nouvelle configuration
- **API** : 1 → **5** réplicas  
- **Reverse proxy** : 1 → **3** réplicas  
- **Frontend** : 1 → **2** réplicas  
- **Base de données** : reste à **1** (pas de réplication pour ce TP)

Commande pour scaling :

```bash
docker service scale woodytoys_api=5 woodytoys_reverse=3 woodytoys_front=2
```

#### Résultats après scaling

- **Test de charge (5 requêtes simultanées)** :  
  - Avant scaling : **≈ 20 s**  
  - Après scaling : **≈ 8 s**  

- Les réponses arrivent en **ordre aléatoire**, ce qui prouve que le **load balancing** entre réplicas fonctionne.

- La **latence unitaire** pour les endpoints lourds reste presque identique → nécessité de mettre en place un **cache** ou d’optimiser le code applicatif.


## 2. Mise en place d’un cache (Redis)

### Ajout du service dans `stack.yml`

```yaml
services:
  redis:
    image: redis:alpine
    ports:
      - "6379:6379"
    deploy:
      replicas: 1
```

## 3. Mise en place d’un CDN

Nous sommes pauvres

## 4. Optimisation de la Base de Données

### Stratégie proposée
- Mise en place d’une **réplication** :
  - Un serveur **primaire** pour les écritures
  - Un ou plusieurs **réplicas** pour les lectures
- Modification du code API pour router les **SELECT** vers les réplicas.

### Avantages attendus
- Réduction de la charge sur le primaire
- Latence plus faible pour les requêtes de lecture (`GET /api/products/last`)
