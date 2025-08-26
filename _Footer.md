# Micro-services
On a structuré 3 micro-services pour tester notre architecture:
```api
/api
/api_produits
/api_etc
```

## Architecture Woody Microservices
### Qu'avez-vous dû adapter dans vos containers pour implémenter ces changements ?
> On a ajouté deux autres services ``api_produits`` et ``api_etc`` en utilisant le même Docker, mais lancés sous forme d'autres services dans le docker-compose.yml.

### Qu'avez-vous changé dans votre configuration nginx ?
> On à modifié le default.conf du Proxy Reverse pour implémenter les redirections vers les différents services API.

```nginx
server {
    listen 8080;

    # Route spécifique prioritaire : /api/products/last
    location ^~ /api/products/last {
        proxy_pass http://api_produits:5000/api/products/last;
    }

    # Route générique pour les produits avec paramètre
    location ~ ^/api/products/(.*) {
        proxy_pass http://api_produits:5000/api/products/$1;
    }

    # Redirection des autres appels API
    location /api {
        proxy_pass http://api:5000;
    }

    # Redirection du trafic vers le frontend
    location / {
        proxy_pass http://front:80;

        # Limitation du débit pour simuler une situation de trafic élevé
        limit_rate 300k;
    }
}
```
<img width="981" height="571" alt="image" src="https://github.com/user-attachments/assets/fb6ad7f5-8f40-4aad-a06d-62f10a7eec97" />

# Communication Asynchrone
## Mise en place de RabbitMQ
*On à découver RabbitMQ comme système de messagerie asynchrone implémentable dans Docker Swarm.*

Le service api expose une route **GET** ``/api/orders/do?order=<x>``.

Cette route publie un message dans une queue orders.
On a l’ID du message de la commande et le produit commandé, au format UUID:<**prod_name**>.

Configuration RabbitMQ
```rabbitmq
rabbitmq:
  image: rabbitmq:3-management
  ports:
    - "15672:15672"
  networks:
    - woody-net
```

## Paramètres à prendre en compte
Le **nom du service** RabbitMQ doit être contactable via Swarm.

L’interface Web est exposée sur le port 15672 pour effectuer des vérifications et déplanter certains services.

### Adaptations apportées
> Côté api
- **Manager**:
  - **Python**: Publication de message via RabbitMQ lors des call ``/api/orders/do=<x>``
- **Worker**:
  - **Service séparé qui consomme les messages de la queue orders via une fonction process_order()**

# API Gateway
Configuration recommandée:
```conf
limit_req_zone $binary_remote_addr zone=client_ip_10rs:1m rate=1r/s;
limit_req_zone $http_apikey zone=apikey_200rs:1m rate=200r/s;
Application combinée dans les endpoints critiques :

limit_req zone=client_ip_10rs burst=5 nodelay;
limit_req zone=apikey_200rs burst=20 nodelay;
Réponse HTTP en cas d'abus : 429 Too Many Requests
```

Tester la validité de la configuration (pour prévenir des crash et plantages):
```bash
nginx -t
```

Tester la charge via une client HTTPRequests (Postman ou XHRResponseXML):
```bash
ab -n 1
00 -c 5 http://54.36.180.56/api/ping
```