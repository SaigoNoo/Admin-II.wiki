
# Analyse de sécurité – TP3 à TP7

---

## 0. Notre schéma réseau:
![img](https://media.discordapp.net/attachments/1408097694693720126/1410529595500793948/IMG_5796.jpg?ex=68b1598d&is=68b0080d&hm=96b25c02d1f48e17bbc6e1b5bee7a03f06fc13ae8c165ba46d5d56413b72c923&=&format=webp&width=818&height=740)

---

## 1. Hôte Docker / VPS – TP3 : Sécurisation du VPS

### a) Identifier les biens à protéger
- **Système d’exploitation du VPS (debian)** : la base sur laquelle tous les services tournent.  
- **Comptes utilisateurs et privilèges** : éviter les accès non autorisés.  
- **Conteneurs Docker** : isolation des applications, intégrité des images et des volumes.  
- **Données sensibles** : fichiers de configuration, bases de données locales, clés privées, certificats.  
- **Réseau du VPS** : éviter l’exposition inutile des ports et services.

### b) Vulnérabilités et menaces
- **Accès SSH non sécurisé** : mot de passe faible, root autorisé, absence de clé SSH.  
- **Services exposés sur le réseau** : ports ouverts non nécessaires pouvant être exploités.  
- **Conteneurs mal configurés** : images non mises à jour, conteneurs en mode privilégié.  
- **Logiciels non patchés** : vulnérabilités connues du noyau de l'OS ou de Docker.  
- **Mauvaises permissions sur fichiers sensibles** : configuration, clés, mots de passe stockés en clair.

### c) Évaluation des risques
| Risque | Impact | Probabilité | Niveau de risque |
|--------|--------|------------|----------------|
| Intrusion via SSH | Très élevé (accès root possible) | Moyen | Élevé |
| Compromission conteneur Docker | Élevé (données et services impactés) | Moyen | Moyen-Élevé |
| Vol de données sensibles | Très élevé | Moyen | Élevé |
| Exploitation de services non sécurisés | Moyen | Moyen | Moyen |

### d) Contre-mesures
- **SSH sécurisé** : désactiver root, utiliser clés publiques/privées, changer le port par défaut.  
- **Firewall et limitation d’accès** : UFW ou iptables pour limiter les ports accessibles, notamment SSH et services Docker.  
- **Mises à jour régulières** : OS et Docker, corriger les vulnérabilités connues.  
- **Isolation des conteneurs** : limiter les privilèges, utiliser des images officielles et vérifiées.  
- **Surveillance** : historique de connexion (SSH, Docker logs), alertes pour comportements anormaux.

### e) Risques résiduels et plan de réaction
- Risque résiduel : attaques ciblées sur Docker.  
- Détection : monitoring continu des logs.  
- Réaction : isolation immédiate du conteneur ou du VPS, restauration depuis snapshot

### f) Évaluation et maintenance
- Audit périodique des comptes, des conteneurs et des configurations.  
- Tests de pénétration internes pour vérifier l’efficacité des mesures.  
- Mise à jour continue et documentation des procédures.

---

## 2. Service DNS – TP4 : Bind9

### a) Identifier les biens à protéger
- **Fichiers de zone DNS** : contiennent les enregistrements critiques.  
- **Serveur DNS** : sa disponibilité et son intégrité sont essentielles.  
- **Résolutions DNS** : garantir que les clients reçoivent les bonnes adresses IP.

### b) Vulnérabilités et menaces
- **Transfert de zone non restreint** : divulgation complète des zones DNS.  
- **Cache poisoning** : modification malveillante des entrées DNS en cache.  
- **Exploitation de vulnérabilités Bind9** : anciennes versions avec failles connues.  
- **Attaques DDoS** : saturation du serveur par requêtes massives.  

### c) Évaluation des risques
| Risque | Impact | Probabilité | Niveau de risque |
|--------|--------|------------|----------------|
| Modification des enregistrements DNS | Très élevé (redirection vers serveur malveillant) | Moyen | Élevé |
| DDoS sur serveur DNS | Élevé (indisponibilité du service) | Moyen | Moyen-Élevé |
| Fuite de zone | Moyen | Faible à Moyen | Moyen |

### d) Contre-mesures
- Restreindre les transferts de zone à des IP autorisées.  
- Activer DNSSEC pour assurer l’intégrité des résolutions.  
- Mettre à jour Bind9 et configurer correctement les access-lists.  
- Surveillance des logs DNS et alertes sur comportements suspects.  
- Limiter le nombre de requêtes par client pour prévenir les DDoS simples.

### e) Risques résiduels et plan de réaction
- DDoS massif via amplification DNS difficile à prévenir localement.  
- Détection : monitoring du trafic DNS, alertes.  
- Réaction : bascule vers un serveur DNS secondaire, analyse du trafic, ajustement des règles firewall.

### f) Évaluation et maintenance
- Vérification régulière de l’intégrité des fichiers de zone.  
- Tests de résolution depuis l’extérieur pour détecter des manipulations.  
- Audits périodiques de la configuration et des logs.

---

## 3. Service Web – TP5 & TP6 : NGINX

### a) Identifier les biens à protéger
- **Site web et contenu** : pages, fichiers multimédias, bases de données.  
- **Fichiers de configuration NGINX** : contiennent routes, accès et règles de sécurité.  
- **Certificats SSL/TLS** : assurer le chiffrement HTTPS.  
- **Services associés** : PHP, bases de données, API backend.  

### b) Vulnérabilités et menaces
- **Injection SQL ou XSS** : attaques via formulaires ou API.  
- **Accès non autorisé aux fichiers** : fichiers de configuration ou backups exposés.  
- **Mauvaise configuration SSL/TLS** : versions faibles ou absence de chiffrement.  
- **Modules non sécurisés** : plugins ou extensions vulnérables.  
- **Déni de service applicatif** : surcharge du serveur web.

### c) Évaluation des risques
| Risque | Impact | Probabilité | Niveau de risque |
|--------|--------|------------|----------------|
| Défiguration ou vol de données | Très élevé | Moyen | Élevé |
| Interception de données | Moyen | Moyen | Moyen |
| Accès aux fichiers sensibles | Très élevé | Faible à Moyen | Élevé |
| Déni de service | Moyen | Moyen | Moyen |

### d) Contre-mesures
- Configurer HTTPS avec certificats valides et sécurité renforcée (TLS 1.3, HSTS).  
- Restreindre les permissions sur fichiers et répertoires.  
- Désactiver les modules ou extensions non nécessaires.  
- WAF ou règles NGINX pour bloquer injections et comportements suspects.  
- Surveillance des logs et alertes sur anomalies.

### e) Risques résiduels et plan de réaction
- Détection : logs d’accès, alertes sur erreurs inhabituelles.  
- Réaction : patch immédiat, restauration depuis sauvegarde propre, communication si données exposées.

### f) Évaluation et maintenance
- Vérification régulière des certificats et configurations TLS.  
- Audits de sécurité périodiques (scan vulnérabilités, tests d’intrusion).  
- Mise à jour continue des composants du serveur web.

---

## 4. Service Mail (Général)

### a) Identifier les biens à protéger
- **Comptes utilisateurs** : éviter le vol d’identité et d’informations.  
- **Contenu des mails** : confidentialité et intégrité.  
- **Serveur SMTP/IMAP** : disponibilité et sécurité.  

### b) Vulnérabilités et menaces
- **Accès non autorisé** : comptes piratés, mot de passe faible.  
- **Spam et phishing** : propagation de mails malveillants.  
- **Vol de données sensibles** : interception en transit si pas de TLS.  
- **Exploits du serveur mail** : vulnérabilités logicielles.

### c) Évaluation des risques
| Risque | Impact | Probabilité | Niveau de risque |
|--------|--------|------------|----------------|
| Compromission d’un compte | Élevé | Moyen | Élevé |
| Vol de données sensibles | Très élevé | Moyen | Élevé |
| Spam ou phishing | Moyen | Élevé | Moyen |

### d) Contre-mesures
- Authentification forte : mots de passe complexes.
- TLS pour toutes les communications SMTP/IMAP.  
- Anti-spam et anti-malware sur le serveur.  
- Journaux détaillés et surveillance des connexions.

### e) Risques résiduels et plan de réaction
- Détection : monitoring et alertes automatiques.  
- Réaction : isolation du serveur, rotation des mots de passe, restauration de comptes compromis.

### f) Évaluation et maintenance
- Mises à jour régulières du serveur mail.  
- Vérification de la configuration TLS et SPF/DKIM/DMARC.  
- Revues systématiques et régulières, tests d’intrusion interne.