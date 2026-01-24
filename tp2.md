# TP2 Part1 : Network Setup

## 1. Topologie GNS

## 2. Tableau d'adressage

| Machine | LAN1 | LAN2 |
| --- | --- | --- |
| `r1.tp2.efrei` | `10.2.1.254` | `10.2.2.254` |
| `sw1.tp2.efrei` | x | x |
| `sw2.tp2.efrei` | x | x |
| `node1.tp2.efrei` | `10.2.1.11` | x |
| `node2.tp2.efrei` | `10.2.1.12` | x |
| `node3.tp2.efrei` | x | `10.2.2.11` |
| `node4.tp2.efrei` | x | `10.2.2.12` |

## 3. Clicodrome

➜ **Place la topologie dans GNS**

## 4. Conf routeur

> A réaliser sur la machine `r1.tp2.efrei` (routeur Cisco).

### A. Global

➜ **Définir un nom de domaine pour le routeur**

- le nom demandé : `r1.tp2.efrei`


### B. Conf LAN

> Référez-vous au **[Mémo Cisco](../../memo/cisco/index.md)**.

➜ **Définir les adresses IP du routeur dans LAN1 et dans LAN2**


---

## 5. Conf switches

> A réaliser sur les deux switches Cisco.

➜ **Définir un nom sur les deux switches**

---

## 6. Clients !

---

## 7. Proof or lie

🌞 **Tout le monde doit pouvoir se `ping`**
VPCS> ping 10.2.1.12

84 bytes from 10.2.1.12 icmp_seq=1 ttl=64 time=21.279 ms
84 bytes from 10.2.1.12 icmp_seq=2 ttl=64 time=5.560 ms
84 bytes from 10.2.1.12 icmp_seq=3 ttl=64 time=2.910 ms
84 bytes from 10.2.1.12 icmp_seq=4 ttl=64 time=2.086 ms

84 bytes from 10.2.2.11 icmp_seq=1 ttl=63 time=45.388 ms
84 bytes from 10.2.2.11 icmp_seq=2 ttl=63 time=25.862 ms
84 bytes from 10.2.2.11 icmp_seq=3 ttl=63 time=14.001 ms
84 bytes from 10.2.2.11 icmp_seq=4 ttl=63 time=21.755 ms
84 bytes from 10.2.2.11 icmp_seq=5 ttl=63 time=16.181 ms

![Wireshark](assets/meme/wireshark.png)



📁 [p1_routed.pcapng](./p1_routed.pcapng)


➜ [**Lien direct par la partie 2 if you please**](2_internet.md)


# TP2 Part2 : C'est mieux avec internet

**Une deuxième partiiiie pour donner un accès internet à tout le monde.**

Ca se passe en deux temps :

- d'abord on fait en sorte que le routeur ait un accès internet
- puis, on configure un NAT sur le routeur pour que les clients des LANs puissent profiter de l'accès internet du routeur

![WiFi not working](assets/meme/wifi_not_working.png)

## 1. Accès internet routeur

> A réaliser sur le routeur Cisco `r1.tp2.efrei`.

➜ **Configurer une adresse IP sur l'interface qui pointe vers le nuage GNS3**

- il faut récupérer une adresse IP en DHCP
- vérifier que vous avez bien récupéré une adresse IP avec un `show ip int br` en mode `enable`

🌞 **Prouver que...**
R1#ping 8.8.8.8

R1#ping 1.1.1.1

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 1.1.1.1, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 16/25/44 ms
R1#ping 1.1.1.1



➜ **Wireshark this**


📁 [p1_no_nat.pcapng](./p1_no_nat.pcapng)

---

## 2. Accès internet clients

➜ **Configurer un NAT simpliste sur votre routeur**


🌞 **Proooooooooof or lie**

- 
VPCS> ping 1.1.1.1

84 bytes from 1.1.1.1 icmp_seq=1 ttl=58 time=30.589 ms
84 bytes from 1.1.1.1 icmp_seq=2 ttl=58 time=33.840 ms
84 bytes from 1.1.1.1 icmp_seq=3 ttl=58 time=98.402 ms
84 bytes from 1.1.1.1 icmp_seq=4 ttl=58 time=48.258 ms
84 bytes from 1.1.1.1 icmp_seq=5 ttl=58 time=37.110 ms



➜ **Wireshark this**

- lancer Wireshark sur le câble entre `r1.tp2.efrei` et le nuage GNS
- capturer un `ping` de `node1` vers `1.1.1.1`
- vous devriez le voir passer, avec une réponse cette fois
- si vous voulez capter ce qu'il se passe : 

    - regardez l'adresse IP source du paquet `ping`
    - vous devriez voir l'adresse IP de `r1` : **`r1` a modifié le paquet pour mettre sa propre IP** : c'est le NAT en action

📁 [p1_nat.pcapng](./p1_nat.pcapng)

---

➜ **Gimme the config !**


- c'était la dernière conf routeur pour ce TP
- je veux la `running-config` dans le compte-rendu

📁 [r1_running_confix.txt](./r1_running_config.txt)

- contient toute la `running-config` de `r1`

## 3. Vrai accès internet clients

Ce serait quand même mieux de pouvoir aller sur des sites web, classiquement, et pas juste `ping` des adresses IP publiques nan ?

Autrement dit : ce serait bien de pouvoir *résoudre des noms*. Faire en sorte qu'un client puisse visiter `efrei.fr` par exemple.

Pour ce faire, nos clients doivent connaître l'adresse IP d'un serveur DNS? qui est joignable depuis leur réseau.

Bon bah maintenant qu'ils ont un accès internet, suffit de leur renseigner un DNS public comme `1.1.1.1` (serveur DNS public gracieusement hébergé par Cloudflare).

➜ **Configurer `1.1.1.1` comme serveur DNS sur tous les clients**

- une simple commande sur les VPCS
- je rappelle que vous pouvez utiliser `?` sur les VPCS pour avoir la liste des commandes dispos
- y'en a une qui permet de définir l'adresse IP d'un serveur DNS

🌞 **Prove it**

- depuis `node1`, effectuez un `ping` vers `efrei.fr`

VPCS> ping efrei.fr
efrei.fr resolved to 51.210.229.203

84 bytes from 51.210.229.203 icmp_seq=1 ttl=53 time=41.706 ms
84 bytes from 51.210.229.203 icmp_seq=2 ttl=53 time=50.142 ms
84 bytes from 51.210.229.203 icmp_seq=3 ttl=53 time=41.024 ms
84 bytes from 51.210.229.203 icmp_seq=4 ttl=53 time=42.506 ms
84 bytes from 51.210.229.203 icmp_seq=5 ttl=53 time=44.512 ms


---

## 4. DHCP again

➜ **Ajouter une machine dans l'infra : `dhcp.tp2.efrei`**

- il est dans le LAN1
- c'est une machine Rocky Linux

| Machine | LAN1 | LAN2 |
| --- | --- | --- |
| `dhcp.tp2.efrei` | `10.2.1.253` | x |

➜ **Configurer le réseau de `dhcp.tp2.efrei`**

  sudo nmtui
- définir l'adresse IP demandée
- définir l'adresse de la passerelle (notre `r1`)
- définir l'adresse d'un serveur DNS : `1.1.1.1`



??? hint

    Je vous recommande **foooort** de réutiliser le cheat du TP1 et d'ajouter une carte host-only à votre VM en scred, pour vous connecter en SSH.

➜ **Installer un serveur DHCP**

- récupérez tout ce que vous avez fait au TP1
- votre configuration doit permettre au serveur DHCP de :

domain-needed
bogus-priv
strict-order
user=dnsmasq
group=dnsmasq
local-service=host
expand-hosts
dhcp-range=10.2.1.100,10.2.1.200,255.255.255.0,12h
dhcp-option=option:router,10.2.1.254
dhcp-option=option:dns-server,1.1.1.1
interface=enp0s9
conf-dir=/etc/dnsmasq.d,.rpmnew,.rpmsave,.rpmorig

🌞 **Test test test** : ajouter un nouveau VPCS au LAN1, le bro `node5.tp2.efrei`

DDORA IP 10.2.1.164/24 GW 10.2.1.254

VPCS> save
Saving startup configuration to startup.vpc
.  done

VPCS> ping efrei.fr
efrei.fr resolved to 51.210.229.203

84 bytes from 51.210.229.203 icmp_seq=1 ttl=53 time=58.456 ms
84 bytes from 51.210.229.203 icmp_seq=2 ttl=53 time=62.944 ms
84 bytes from 51.210.229.203 icmp_seq=3 ttl=53 time=42.400 ms
84 bytes from 51.210.229.203 icmp_seq=4 ttl=53 time=37.919 ms
84 bytes from 51.210.229.203 icmp_seq=5 ttl=53 time=42.724 ms


# TP2 Part3 : Time to attack all this

## 1. Intro



## 2. Machine attaquante

??? note

    Vous pouvez parfaitement réutiliser votre machine du TP1.

➜ **Introduisez votre machine attaquante dans la topologie**

- dans le LAN1
- je vous laisse libre de la conf réseau : IP statique ou DHCP, c'est toi l'attaquant, do what you want !
- Machine kali
- nmcli
- nmtui 
- mettre l'adresse ip commencant par 10.2.1.?? pour LAN 1
- enregistrer
- nmcli
- ok
  
  ┌──(kali㉿kali)-[~]
└─$ ping 10.2.1.11
PING 10.2.1.11 (10.2.1.11) 56(84) bytes of data.
64 bytes from 10.2.1.11: icmp_seq=1 ttl=64 time=5.94 ms
64 bytes from 10.2.1.11: icmp_seq=2 ttl=64 time=2.84 ms
64 bytes from 10.2.1.11: icmp_seq=3 ttl=64 time=3.21 ms

ok


## 3. ARP spoofing

➜ **Avec du *ARP spoofing*, mener une attaque MITM entre `node1` et `r1`**

- je recommande toujours `arpspoof`, but as you want

➜ **You guessed it : Wireshark this**

- lancez Wireshark sur la machine attaquante
- **directement sur la machine attaquante, pas depuis GNS**
- capturez le trafic qui circule quand `node1` envoie des `ping` vers `efrei.fr`


📁[p3_arp_mitm.pcapng](./p3_arp_mitm.pcapng)
- on doit voir un beau spam de ARP (vers la passerelle, et vers le client victime `node1`)
- on doit voir des `ping` qui viennent de `node1` et qui vont vers l'adresse IP publique qui correspond à `efrei.fr`
- **ha et du coup** on doit aussi voir la requête DNS du client qui est partie vers `1.1.1.1`, avec la réponse 

??? note

    **La requête DNS est envoyée automatiquement et spontanément par un client qui a besoin de contacter un nom de domaine** ; comme ici `efrei.fr`.  
    Vous la trouverez donc forcément **avant** les `ping` : le client doit la faire avant pour apprendre l'adresse IP de `efrei.fr`.  
    La réponse du serveur DNS (vous pouvez le voir dans Wireshark si vous êtes attentifs), c'est l'adresse IP qui correspond à `efrei.fr`.  
    Une fois la réponse reçue, le client a appris l'adresse IP du serveur `efrei.fr` et peut donc envoyer des `ping` vers cette adresse.

![ARP poisoning](assets/meme/arp_poisoning.svg)

## 4. DHCP spoofing

???+ warning

    **De toute évideeeeence, coupez votre attaque ARP en cours avant de procéder à la suite, et mener la deuxième attaque.**  
    Bah ouais, dans les deux cas on finit en MITM, pas utile de faire les deux.  
    T'envoies pas deux équipes de cambriolage différentes cambrioler la même banque, si ? T'es tordu. Comment ça j'suis tordu ?

➜ **Installer votre rogue DHCP server**

domain-needed
bogus-priv
strict-order
user=dnsmasq
group=dnsmasq
local-service=host
expand-hosts
dhcp-range=10.2.1.201,10.2.1.250,255.255.255.0,12h
dhcp-option=option:router,10.2.1.254
dhcp-option=option:ip,10.2.1.253
dhcp-option=option:dns-server,1.1.1.1
interface=enp0s9
conf-dir=/etc/dnsmasq.d,.rpmnew,.rpmsave,.rpmorig

### B. Proofs

🌞 **Test test test** : ajouter un nouveau VPCS au LAN1, le bro `node6.tp2.efrei`

- demander une adresse IP en DHCP avec lui
🌞VPCS> ip dhcp
DORA IP 10.2.1.233/24 GW 10.2.1.254


- constater que vous pouvez instantanément `ping efrei.fr`, **malheureusement**
VPCS> ping efrei.fr
efrei.fr resolved to 51.210.229.203

84 bytes from 51.210.229.203 icmp_seq=1 ttl=52 time=41.179 ms
84 bytes from 51.210.229.203 icmp_seq=2 ttl=52 time=36.163 ms
84 bytes from 51.210.229.203 icmp_seq=3 ttl=52 time=38.102 ms
84 bytes from 51.210.229.203 icmp_seq=4 ttl=52 time=42.075 ms
84 bytes from 51.210.229.203 icmp_seq=5 ttl=52 time=40.871 ms

➜ **You guessed it : Wireshark this**

- lancez Wireshark sur la machine attaquante
- **directement sur la machine attaquante, pas depuis GNS**
- capturez le trafic qui circule quand `node6` envoie des `ping` vers `efrei.fr`

📁 [p3_dhcp_mitm.pcapng](./p3_dhcp_mitm.pcapng)

- on doit voir un DORA où vous gagnez la course contre le serveur DHCP légitime du réseau
- on doit voir des `ping` qui viennent de `node6` et qui vont vers l'adresse IP publique qui correspond à `efrei.fr`
- **ha et du coup** on doit aussi voir la requête DNS du client qui est partie vers `1.1.1.1`, avec la réponse

---

➜ **[Part4 : Alors koa c tou ? On refé just la mem choz ke o tp1 enfet enfet ? Bah non.](4_dns_spoof.md)**
