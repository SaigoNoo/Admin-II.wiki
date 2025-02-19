# __**Configuration**__
## __Informations__
```
Addresses IP:
  IPv4: 54.36.181.57
  IPv6: 2001:41d0:302:2200::5e9c

DNS attachés:
  vps-69a439fb.vps.ovh.net (Fourni par OVH)
  ephec.doussis.be (DNS personnel)
``` 

## __Détail sur DNS personnel__
> Le DNS d'OVH étant trop compliqué, j'ai crée une entrée DNS de type A sur mon compte personnel OVH comme présenté dans l'extrait ci-dessous
```txt
ephec        IN A     54.36.181.57
```

## __Webmin__
> Alors oui, c'est un petit plus que je souhaitais vous faire découvrir, il s'agit de **Webmin**...
> Webmin est un logiciel écrit en Perl et qui s'exploite via une Web UI. Ce dernier permet d'avoir un contrôle quasi complet sur l'ensemble de la stack OS du VPS ! Cela couvre:
- la gestion des utilisateurs locaux ou utilisateurs services (samba, etc...)
- gestion des ressources systèmes
- configuration des services à la stack OS (samba, ssh, firewall, apache, mysql / mariadb, ...)
- et pleins d'autres ressources

Il est très utile, d'ailleurs si vous avez les logins, vous pouvez directement vous rendre sur [le lien](https://ephec.doussis.be) qui est chiffré en SSL avec des certificats directement fournis par Let's Encrypt !

## __Monitoring__
J'ai fait usage d'un utilitaire personnel (qui peut être évidemment déployé professionnellement), appelé Uptime Kuma. Il permet de monitorer des ressources réseaux via un beau nombres de sondes différentes. La page de status est disponible [ici](https://webm.doussis.be/status/myservices), mais vous pouvez vous connecter avec les logins admin [ici](https://webm.doussis.be/dashboard)