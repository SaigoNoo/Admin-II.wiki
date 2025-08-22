
## Rapport Troubleshooting

### Bug report - Réponse SERVFAIL

---

### Description du bug

#### Contexte

Lorsqu'on essaye d'accéder à la zone `m1-10.doussis.be` sur notre serveur DNS primaire, la résolution échoue avec le message suivant: 
 `SERVFAIL`

#### Résultat attendu

Lorsque l’on effectue un `dig` sur un resource record de la zone, le serveur DNS est censé répondre `NOERROR`.


```bash
dig @54.36.181.57 m1-10.doussis.be SOA

; <<>> DiG 9.18.33-1~deb12u2-Debian <<>> @54.36.181.57 m1-10.doussis.be SOA
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 48291
;; flags: qr aa rd; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1
;; WARNING: recursion requested but not available

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: a7c930fbc0d045ef0100000067fbde45a4f5b9d9f86a7c4f (good)
;; QUESTION SECTION:
;m1-10.doussis.be.              IN      SOA

;; ANSWER SECTION:
m1-10.doussis.be.       3600    IN      SOA     ns.m1-10.doussis.be. admin.m1-10.doussis.be. 2025082201 14400 3600 604800 86400

;; Query time: 1 msec
;; SERVER: 54.36.181.57#53(54.36.181.57) (UDP)
;; WHEN: Thu Aug 21 14:32:18 UTC 2025
;; MSG SIZE  rcvd: 120
```

#### Résultat obtenu

Nous obtenons la réponse `SERVFAIL` de la part du serveur DNS

---

### Analyse du problème

####  Premier symptôme
- Commande : `dig @54.36.181.57 m1-10.doussis.be SOA`
- Résultat obtenu : `SERVFAIL`
- Conclusion : Il y a un soucis avec la zone DNS.

#### Second symptôme
   - Commande : `docker logs dnsdocker` 
   - Résultat :
 ```bash
21-Aug-2025 15:12:37.421 set up managed keys zone for view _default, file 'managed-keys.bind'
21-Aug-2025 15:12:37.421 not using config file logging statement for logging due to -g option
21-Aug-2025 15:12:37.421 configuring command channel from '/etc/bind/rndc.key'
21-Aug-2025 15:12:37.421 command channel listening on 127.0.0.1#953
21-Aug-2025 15:12:37.421 configuring command channel from '/etc/bind/rndc.key'
21-Aug-2025 15:12:37.421 command channel listening on ::1#953
21-Aug-2025 15:12:37.421 managed-keys-zone: loaded serial 42
21-Aug-2025 15:12:37.421 dns_rdata_fromtext: /etc/bind/zones/tp4.zone:31: syntax error
21-Aug-2025 15:12:37.421 zone m1-10.doussis.be/IN (unsigned): loading from master file /etc/bind/zones/tp4.zone failed: syntax error
21-Aug-2025 15:12:37.421 zone m1-10.doussis.be/IN (unsigned): not loaded due to errors.
 ```
   - Conclusion : Il y a une erreur de syntaxe dans le fichier de zone.

---

### Explication du problème

#### Le bug en lui-même :  
La ligne du Resource Record DKIM publiée dans le fichier de zone DNS était trop longue et avait été inscrite sur une seule ligne. Or, dans les fichiers de configuration DNS, lorsqu’une chaîne est trop longue, elle doit être segmentée sur plusieurs lignes entre guillemets (conformément à la syntaxe BIND, par ex.).

#### L’explication :

-   Comme la ligne n’était pas correctement formatée, le fichier de zone DNS était invalide.
-   Au rechargement/résolution, le serveur DNS n’arrivait pas à parser correctement la zone comportant ce record.
-   Résultat : il ne pouvait pas fournir de réponse correcte pour cette requête et renvoyait une erreur  **SERVFAIL**  aux clients qui interrogeaient ce DKIM record.

### Correction du bug

Découpe du record `TXT` du DKIM, et le répartir sur plusieurs lignes:

```
mail._domainkey.m1-10.doussis.be  IN	TXT	( "v=DKIM1; h=sha256; k=rsa; "
	  "p=MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEApYXDs+rZdpvDA+wDLA"
	  "BKMNIDOdV4cdL+2fNxcaAmxfuNvAqsnY4FVXQCErxrSYsamfvQ9t6Eevqs0jj/mZ"
	  "Qt8B5hNJXdL1+qJxK8aa8VWAn7eTEoHZB/fqtlwfSgkltgXfM+1ePlUQtOo4TeBz"
	  "9305eHa1HJr0la30kLlXll1Fu+3oV8s+y+bGgIiGwfeFl8HRPFJOCbzCqxcFU8Mi"
	  "RDHIAv7PWUIrakTPirYH7LWTuqJqfFp3bfmAK6LADvnl+leQZuRKPDhx2nTGgRvr"
	  "dSdxN5BxYu//UiDYlX/8azyEPQLaq6hpiQgCTQeLZdc5irdFU/iF4znn3/M7gVNEXbrwIDAQAB" 
) 
; ----- DKIM key mail for m1-10.doussis.be
```

Redémarrage le serveur DNS :
```bash
docker restart dnsdocker
```

---

### Validation

#### Procédure de validation :

1. Commande 1 : `dig @54.36.181.57 m1-10.doussis.be SOA`
   - Résultat attendu : Le serveur doit répondre normalement avec les informations SOA.
2. Commande 2 : Utiliser Zonemaster pour vérifier la résolution DNS.
   - Résultat attendu : Le test Zonemaster ne doit plus signaler d’erreurs critiques. (Il met une dizaine de minutes avant de signaler l’erreur `SERVFAIL` lorsqu’on essaie de reproduire le bug.)

#### Vérification

- Avant : **insérer screenshot avant bug**
- Après : **insérer screenshot après bug**
- Note : L’erreur dans la délégation est normale, car un serveur secondaire a été établi pour la redondance, et il n’est pas encore enregistré dans la zone parente.

#### Trace Wireshark
<img width="1401" height="139" alt="Capture d’écran 2025-08-22 à 16 28 35" src="https://github.com/user-attachments/assets/b540c85d-1ed4-4b07-a3ad-e95d28402536" />
