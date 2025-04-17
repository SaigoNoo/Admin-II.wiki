# Description

Bind9 est un service qui permet, une fois écouté par une machine, de fournir des addresses IP sur base d'un nom de
domaine. C'est à dire, que vous pouvez vous inventer n'importe quel DNS, toutes personnes étant connectés à votre DNS,
seront en capacité d'avoir une résolution IP sur n'importe quel domaine.

## Alors pourquoi payer un nom de domaine ?

Ah, ça, c'est la grande question ! En fait, vous n'avez pas la possibilité de relier votre DNS a celle des autorités
DNS ! Ducoup, si votre professeur essaye de taper votre nom de domaine, via n'importe quel PC, et bien, vous aurez droit
à un beau: **This site can’t be reached**

# Dans le VPS

## Lancement initial

On peut dans un premier temps lancer bind9 via cette commande docker.<br>
Que signifie la commande suivante ?

```bash
docker run -d \
  --name dns \
  -p 53:53/udp \
  -p 53:53/tcp \
  internetsystemsconsortium/bind9:9.18
```

| ***commande***                      | ***description***                                                   |
|-------------------------------------|---------------------------------------------------------------------|
| run                                 | Éxécuter directement une image                                      |
| --name                              | Donner un nom à l'instance docker qui sera lancée                   |
| -p                                  | Défnir le port hote:docker                                          |
| internetsystemconsortium/bind9:9.18 | D'où provient l'image docker ! Ainsi que la version qui est la 9.18 |

## Potientels problèmes:

### *address already in use*

**address already in use** signifie que le port 53:53 (celui défini dans le paramètre `-p`), est déjà utilisé ! En général, c'est que vous avez installé `bind9` sur la stack OS de Debian !**
```text
docker: Error response from daemon: failed to set up container networking: driver failed programming external connectivity on endpoint dns (...<id>...): failed to bind host port for 0.0.0.0:53:172.17.0.2:53/tcp: address already in use
```

La solution serait d'utiliser lsof, un utilitaire qui indique quel service est lié au port !<br>
Et éxécuter la commande: `lsof -i :53`
```bash
COMMAND   PID            USER   FD   TYPE DEVICE SIZE/OFF NODE NAME
systemd-r 285 systemd-resolve   17u  IPv4  12661      0t0  UDP 127.0.0.53:domain 
systemd-r 285 systemd-resolve   18u  IPv4  12662      0t0  TCP 127.0.0.53:domain (LISTEN)
systemd-r 285 systemd-resolve   19u  IPv4  12663      0t0  UDP 127.0.0.54:domain 
systemd-r 285 systemd-resolve   20u  IPv4  12664      0t0  TCP 127.0.0.54:domain (LISTEN)
```
*Comme vous le voyez ici, systemdd-resolve est responsable, c'est à dire, bind9 qui se réserve le port !*<br>
Ce que vous pouvez faire: `sudo apt-get remove bind9 --purge && sudo reboot`<br>
Ainsi, vous supprimez le bind9 de la stackOS, et le port 53 n'est plus utilisé au démarrage !