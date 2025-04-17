# TP4: Configuerer un DNS
## Description
Bind9 est un service qui permet, une fois écouté par une machine, de fournir des addresses IP sur base d'un nom de domaine. C'est à dire, que vous pouvez vous inventer n'importe quel DNS, toutes personnes étant connectés à votre DNS, seront en capacité d'avoir une résolution IP sur n'importe quel domaine.

### Alors pourquoi payer un nom de domaine ?
Ah, ça, c'est la grande question ! En fait, vous n'avez pas la possibilité de relier votre DNS a celle des autorités DNS ! Ducoup, si votre professeur essaye de taper votre nom de domaine, via n'importe quel PC, et bien, vous aurez droit à un beau: **This site can’t be reached**

## Dans le VPS
### Lancement initial 
```bash
docker run -d \
  --name dns \
  -p 53:53/udp \
  -p 53:53/tcp \
  internetsystemsconsortium/bind9:9.18
```
### Potientels problèmes:
#### address already in use
blablabla
```text
docker: Error response from daemon: failed to set up container networking: driver failed programming external connectivity on endpoint dns (...<id>...): failed to bind host port for 0.0.0.0:53:172.17.0.2:53/tcp: address already in use
```
blablabla
Si pas installé:
`sudo apt-get install lsof -y`
blablabla
`lsof -i :53`
```bash
COMMAND   PID            USER   FD   TYPE DEVICE SIZE/OFF NODE NAME
systemd-r 285 systemd-resolve   17u  IPv4  12661      0t0  UDP 127.0.0.53:domain 
systemd-r 285 systemd-resolve   18u  IPv4  12662      0t0  TCP 127.0.0.53:domain (LISTEN)
systemd-r 285 systemd-resolve   19u  IPv4  12663      0t0  UDP 127.0.0.54:domain 
systemd-r 285 systemd-resolve   20u  IPv4  12664      0t0  TCP 127.0.0.54:domain (LISTEN)
```