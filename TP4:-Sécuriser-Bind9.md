
# __**Sécurisation de Bind9**__
## Dangers possibles:
|Menace|Probabilité|Impact|Contre-mesure|
|-|-|-|-|
|MID: Man In The Middle|Fort|Fort|DoH|
|Spoofing|Fort|Fort|DNSSEC|
|DDoS|Faible|Moyen|Structure solide du réseau |

## DNSSEC
DNSSEC est un mécanisme qui va nous permettre de signer chaque ressource record afin d'assurer auprès du client que:
- La ressource record n'a pas été modifiée
- La ressource record vient bien de la zone d'origine qu'on a défini dans les fichiers zone.conf

Ainsi on ne peut pas tromper le client et truquer les IP associées a un DNS !

### __Procédure__
On doit juste modifier notre Zone et ajouter les deux lignes suivantes:
```conf
zone "ns1.ephec-dns.be." {
  ...
  inline-signing yes;
  dnssec-policy default;
  ...
};
```
| Clé | Définition |
|- | -|
|inline-signing yes| Les signatures seront automatiquement stockées dans un fichier .signed par bind9 |
|dnssec-policy default| On va employer les paramètres par défaut de DNSSEC (aussi appelé stratégie) |

## Configurer les zones est ce qu'il y a de mieux
En effet on peut limiter des accès a des zones, limiter les queries a des IP.
Voici un bref et rapide brief de ce que Bind9 propose:
| Option                         | Description                                                                 | Exemple                                                              |
|-------------------------------|-----------------------------------------------------------------------------|----------------------------------------------------------------------|
| `type master\|slave`          | Définit le rôle de la zone (maître ou esclave)                             | `type master;`                                                       |
| `file`                        | Chemin vers le fichier de zone                                              | `file "/etc/bind/zones/db.monsite.zone";`                           |
| `allow-query`                 | Qui peut faire des requêtes sur la zone                                     | `allow-query { any; };` ou `allow-query { 192.168.1.0/24; };`       |
| `allow-transfer`              | Qui peut faire un **zone transfer (AXFR)**                                  | `allow-transfer { none; };` ou `{ 10.0.0.1; };`                     |
| `allow-update`                | Qui peut modifier dynamiquement la zone (attention, ⚠️ sensible !)          | `allow-update { none; };`                                           |
| `allow-update-forwarding`     | Si un serveur esclave peut relayer des updates dynamiques                   | `allow-update-forwarding { none; };`                                |
| `also-notify`                 | Autres serveurs à notifier lors de maj (en plus de ceux listés en NS)       | `also-notify { 10.0.0.2; };`                                        |
| `auto-dnssec maintain`        | Gère automatiquement les signatures DNSSEC                                 | `auto-dnssec maintain;` (déprécié avec `dnssec-policy`)             |
| `dnssec-policy`               | Applique une politique DNSSEC automatisée                                   | `dnssec-policy default;`                                            |
| `inline-signing`              | Active la signature automatique de la zone                                  | `inline-signing yes;`                                               |
| `key-directory`               | Répertoire contenant les clés DNSSEC                                        | `key-directory "/etc/bind/keys";`                                   |
| `sig-validity-interval`       | Durée de validité des signatures DNSSEC (en jours)                          | `sig-validity-interval 30;`                                         |
| `notify`                      | Active les notifications de changements aux esclaves                        | `notify yes;`                                                       |
| `max-journal-size`            | Taille max du journal pour les mises à jour dynamiques                      | `max-journal-size 1m;`                                              |
| `check-names`                 | Contrôle la syntaxe des noms (warn, fail, ignore)                           | `check-names master warn;`                                          |

###
<img width="2513" height="139" alt="image" src="https://github.com/user-attachments/assets/d558e448-4df9-4173-a840-5c30c4188c32" />
