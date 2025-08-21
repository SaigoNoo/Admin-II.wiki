# Description
Dans ce TP, nous allons créer un serveur Mail (SMTP & IMAP) via Postfix et Dovecot.
Pour la réalisation de ce TP, nous avons apporté quelques modifications dans la zone du TP4.

```
$TTL 86400
@       IN  SOA ns1.m1-10.doussis.be. admin.m1-10.doussis.be. (
            2025061001 ; Serial
            3600       ; Refresh
            1800       ; Retry
            1209600    ; Expire
            86400 )    ; Minimum TTL

        IN  NS  ns1.m1-10.ephec-ti.be.
        IN  A   54.36.181.57

ns1     IN  A   54.36.181.57
mail    IN  A   54.36.181.57
www     IN  CNAME   @
@       IN  MX 10 mail.m1-10.doussis.be.
```