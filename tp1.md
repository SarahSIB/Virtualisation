

## 1. Intro


## 2. Tableau d'adressage

Vous utiliserez les IPs suivantes pour cette partie :

| Machine           | Adresse IP    |
| ----------------- | ------------- |
| `node1.tp1.efrei` | `10.1.1.1/24` |
| `node2.tp1.efrei` | `10.1.1.2/24` |

??? warning

    Dans aucun des TPs je ne tolérerai que vous choisissiez/mettiez d'autres adresses que celles que j'indique, quand j'en indique.  
    La raison est simple : vous imposer une adresse, c'est une contrainte. Vous ne pouvez pas choisir une yolo facilité qui sortirai de j'sais pas où (genre le DHCP de Vbox).  
    Ca vous oblige à faire du setup manuel. C'EST PEDAGOGIQUE EN FAIT EN FAIT.

---

## 3. Know your MAC

🌞 **Déterminer l'adresse MAC de vos deux machines**
show

## 4. IP Setup

🌞 **Définir une IP statique sur les deux machines**
ip 10.1.1.1/24
ip 10.1.1.2/24
🌞 **Proof !**
tp1.1> show

NAME   IP/MASK              GATEWAY           MAC                LPORT  RHOST:PORT
tp.1.2 10.1.1.2/24          0.0.0.0           00:50:79:66:68:02  10002  127.0.0.1:10003
       fe80::250:79ff:fe66:6802/64

NAME   IP/MASK              GATEWAY           MAC                LPORT  RHOSTRT
tp1.1  10.1.1.1/24          0.0.0.0           00:50:79:66:68:01  10000  127.01:10001
       fe80::250:79ff:fe66:6801/64


🌞 **Effectuer un `ping` d'une machine à l'autre**

tp1.1> ping 10.1.1.2
84 bytes from 10.1.1.2 icmp_seq=1 ttl=64 time=1.312 ms
84 bytes from 10.1.1.2 icmp_seq=2 ttl=64 time=0.641 ms
84 bytes from 10.1.1.2 icmp_seq=3 ttl=64 time=0.450 ms
84 bytes from 10.1.1.2 icmp_seq=4 ttl=64 time=1.902 ms

tp1.2> ping 10.1.1.1
84 bytes from 10.1.1.1 icmp_seq=1 ttl=64 time=1.010 ms
84 bytes from 10.1.1.1 icmp_seq=2 ttl=64 time=2.498 ms
84 bytes from 10.1.1.1 icmp_seq=3 ttl=64 time=1.350 ms
84 bytes from 10.1.1.1 icmp_seq=4 ttl=64 time=1.129 ms


## 5. Analyze

➜ **Wireshark !**

![alt text](image.png)
![Sniff](assets/meme/wireshark_sniff.png)

🌞 **Protocolz ?**

- C'est le protocole ARP qui est utilisé pour envoyer des pings 
  
📁 [p1_ping.pcapng](./p1_ping.pcapng)


➜ **[Prout. Lien vers la partie 2 : Bring that switch in](2_switch.md)**
*[ARP]: *Adress Resolution Protocol*. Une machine l'utilise spontanément et automatiquement pour apprendre l'adresse MAC d'une autre machine au sein d'un LAN.
*[Bail DHCP]: Ou "DHCP lease" en anglais. Quand un serveur DHCP termine un échange DORA avec un client, il enregistre les infos au sujet de ce client dans un fichier. On appelle ces infos un "bail DHCP". Par exemple il contient l'adresse MAC du client qui a demandé une adresse IP, à quelle heure, une période de validité, ou encore l'adresse IP qui a été proposée à ce client.
*[DHCP]: *Dynamic Host Configuration Protocol*. Une machine peut l'utiliser pour récupérer automatiquement une adresse IP valide au sein d'un LAN, si un serveur DHCP est présent au sein de ce LAN.
*[LAN]: *Local Area Network*. Un réseau local quoi. Pour avoir un réseau local, il faut au moins deux machines connectées physiquement entre elles (avec un câble).
*[MAC]: *Media Access Control*, on parle de *l'adresse MAC* ou *adresse physique*. Une adresse unique au monde, gravée physiquement sur chaque carte réseau, représentée sous forme hexa comme ça : `36:a9:ef:56:db:86`. Si une machine A souhaite envoyer une trame à une machine B, elle DOIT connaître l'adresse MAC de la machine B (elle peut l'apprendre grâce au protocole ARP).
*[VPCS]: *Virtual PC Simulator*. Un ptit client trèèès léger que GNS met à disposition pour de simples tests/simulations.

# Part 2 : Bring that switch in

## 1. Intro



**On va commencer simple : GNS3 fournit des switches tout nuls, prêts à l'emploi.**  
"Tout nuls" parce que les switches GNS3 ont vraiment 0 feature, des vraies multiprises pour le coup.

![Offer a switch](assets/meme/switch.png)

## 2. Tableau d'adressage

Les adresses à utiliser pour cette partie :

| Machine           | Adresse IP    |
| ----------------- | ------------- |
| `node1.tp1.efrei` | `10.1.1.1/24` |
| `node2.tp1.efrei` | `10.1.1.2/24` |
| `node3.tp1.efrei` | `10.1.1.3/24` |


---

## 3. Même chose en fast

🌞 **Déterminer l'adresse MAC de vos trois machines**
🌞 **Définir une IP statique sur les trois machines**

tp1.1  10.1.1.1/24          0.0.0.0           00:50:79:66:68:00  10002  127.0.0.1:10003
fe80::250:79ff:fe66:6800/64

NAME   IP/MASK              GATEWAY           MAC                LPORT  RHOST:PORT
PC1    10.1.1.2/24          0.0.0.0           00:50:79:66:68:01  10004  127.0.0.1:10005
       fe80::250:79ff:fe66:6801/64

NAME   IP/MASK              GATEWAY           MAC                LPORT  RHOST:PORT
VPCS1  10.1.1.3/24          0.0.0.0           00:50:79:66:68:02  10006  127.0.0.1:10007



🌞 **Effectuer des `ping` d'une machine à l'autre**
VPCS> ping 10.1.1.1
4 bytes from 10.1.1.1 icmp_seq=1 ttl=64 time=0.933 ms
84 bytes from 10.1.1.1 icmp_seq=2 ttl=64 time=0.876 ms
84 bytes from 10.1.1.1 icmp_seq=3 ttl=64 time=0.693 ms

VPCS> ping 10.1.1.2
84 bytes from 10.1.1.2 icmp_seq=1 ttl=64 time=0.405 ms
84 bytes from 10.1.1.2 icmp_seq=2 ttl=64 time=0.248 ms
84 bytes from 10.1.1.2 icmp_seq=3 ttl=64 time=0.650 ms


PC1> ping 10.1.1.1                                                             
84 bytes from 10.1.1.1 icmp_seq=1 ttl=64 time=1.350 ms
84 bytes from 10.1.1.1 icmp_seq=2 ttl=64 time=0.440 ms

PC1> ping 10.1.1.3
84 bytes from 10.1.1.3 icmp_seq=1 ttl=64 time=0.660 ms
84 bytes from 10.1.1.3 icmp_seq=2 ttl=64 time=0.772 ms

tp1.1> ping 10.1.1.2
84 bytes from 10.1.1.2 icmp_seq=1 ttl=64 time=2.182 ms
84 bytes from 10.1.1.2 icmp_seq=2 ttl=64 time=0.917 ms

tp1.1> ping 10.1.1.3
84 bytes from 10.1.1.3 icmp_seq=1 ttl=64 time=0.640 ms
84 bytes from 10.1.1.3 icmp_seq=2 ttl=64 time=0.669 ms

( Désolée j'ai tout testé même si j'avais les pong)



## 4. ARP old friend

??? question

    📒 **Si tu sais plus trop ce que c'est ARP, go lire [mon ptit cours de rappel](../../cours/arp/index.md) avec attention.**

Des échanges ARP ont été effectués automatiquement et spontanément par vos clients si les `ping` ont fonctionné jusqu'ici.  
En effet, chaque client **DANS UN LAN**, pour `ping` quelqu'un (ou envoyer n'importe quel autre message), **il DOIT connaître l'adresse MAC de son correspondant**.

ARP est un protocole qui permet à une machine de demander l'adresse MAC d'une autre, **au sein d'un LAN**.



🌞 **Afficher la table ARP de `node1`**

tp1.1> arp

00:50:79:66:68:02  10.1.1.3 expires in 62 seconds
00:50:79:66:68:01  10.1.1.2 expires in 116 seconds


➜ **Capturer un échange ARP**

- clic droit sur les câbles pour lancer Wireshark
- il faut des tables ARP vides sur tous les clients avant de faire les tests
- faites un `ping` de `node1` vers `node2` pour le test (`node1` enverra spontanément et automatiquement une trame ARP)

📁[p2_arp_node2.pcapng](./p2_arp_node2.pcapng)


- **une capture du câble qui part de `node2`**
- on doit voir :

    - une trame ARP qui arrive de `node1`
    - la réponse de `node2`
    - puis quelques pings

📁 [p2_arp_node3.pcapng](./p2_arp_node3.pcapng)

- **une capture du câble qui part de `node3`**
- on doit voir :

    - une trame ARP qui arrive de `node1`
    - rien d'autre : normalement `node3` a ignoré la trame puisqu'elle ne lui était pas destinée

??? tip

    **Je rappelle que c'est à cause de l'adresse MAC de destination `ff:ff:ff:ff:ff:ff` (appelée *adresse de broadcast*) que tout le monde, y compris `node3` reçoit cette trame.**  
    Le comportement légitime et attendu dans ce cas là, c'est que `node3` ignore simplement la trame.

---

➜ **[Gogo part 3 : DHCP is nice](3_dhcp.md)**

*[ARP]: *Adress Resolution Protocol*. Une machine l'utilise spontanément et automatiquement pour apprendre l'adresse MAC d'une autre machine au sein d'un LAN.
*[DHCP]: *Dynamic Host Configuration Protocol*. Une machine peut l'utiliser pour récupérer automatiquement une adresse IP valide au sein d'un LAN, si un serveur DHCP est présent au sein de ce LAN.
*[LAN]: *Local Area Network*. Un réseau local quoi. Pour avoir un réseau local, il faut au moins deux machines connectées physiquement entre elles (avec un câble).
*[MAC]: *Media Access Control*, on parle de *l'adresse MAC* ou *adresse physique*. Une adresse unique au monde, gravée physiquement sur chaque carte réseau, représentée sous forme hexa comme ça : `36:a9:ef:56:db:86`. Si une machine A souhaite envoyer une trame à une machine B, elle DOIT connaître l'adresse MAC de la machine B (elle peut l'apprendre grâce au protocole ARP).
*[VPCS]: *Virtual PC Simulator*. Un ptit client trèèès léger que GNS met à disposition pour de simples tests/simulations.

# Part 3 : DHCP is a nice guy

## 1. Intro

![Topologie n°3](assets/img/topo3.png)

???+ warning

    Pour les clients, toujours libres d'utiliser VPCS ou VMs.  
    **En revanche pour le serveur DHCP (machine `dhcp.tp1.efrei`) il faut une machine Rocky Linux.**  
    N'utilisez pas directement votre VM : clonez-la, et uilisez le clone (comme ça on garde une machine clean prête à cloner pour tous les TPs).

Pour finir ce premier TP, on va mettre en place une 4ème machine : un serveur DHCP.

??? note

    Pour les autres, les clients, vous pouvez réutiliser des VPCS, ou des VMs, à votre guise.

**Le serveur DHCP est chargé d'attribuer des IPs à des clients qui le demandent.**

Ca évite, notamment, la tâche fastidieuse de saisir une IP manuellement.



---

## 2. Tableau d'adressage

| Machine           | Adresse IP      |
| ----------------- | --------------- |
| `node1.tp1.efrei` | `N/A`           |
| `node2.tp1.efrei` | `N/A`           |
| `node3.tp1.efrei` | `N/A`           |
| `dhcp.tp1.efrei`  | `10.1.1.253/24` |

???+ info

    Les adresses IP des trois *nodes* ne sont plus renseignées car le but de cette partie va être de faire en sorte qu'il puisse obtenir *dynamiquement* une IP disponible, qui n'est pas déjà utilisée au sein du réseau par quelqu'un d'autre, grâce au serveur DHCP.

🌞nmtui

## 3. Setuuuup

➜ **Donner un accès Internet à la machine `dhcp.tp1.efrei`**

- pour ce faire, ajoutez une carte réseau NAT à la machine dans VirtualBox, à la main
- une fois la machine démarrée, prouvez en une commande que vous avez un accès internet

???+ warning

    **Cet ajout de carte NAT est temporaire** : c'est juste pour installer le paquet nécessaire pour le serveur DHCP.  
    Dès que vous avez passé votre commande `dnf install`, **IL FAUDRA** enlever la carte NAT et retourner dans le setup normal.  
    Très vite dans les TPs, **on mettra un accès internet direct à l'aide de notre topologie, en incluant des routeurs.**  
    On cheat pour ce TP1 en passant par une carte NAT vu qu'on a pas de routeur :)

🌞 **Installer un serveur DHCP**

- à réaliser sur `dhcp.tp1.efrei`

    - je n'aime pas ré-écrire la roue, et préfère pour vous renvoyer vers des ressources dispos en ligne quand elles sont suffisantes
    - installez un serveur DHCP `dnsmasq` ou `kea`
    - pour des setups simplistes, les tutos/articles de `server-world.info` sont souvent straightforward

- le serveur DHCP doit démarrer automatiquement quand la machine s'allume
- votre serveur DHCP doit attribuer des IP entre `10.1.1.10` et `10.1.1.50`
- toutes les commandes nécessaires dans le compte-rendu please

??? info

[root@vbox ~]# vi /etc/dnsmasq.conf
 709L, 28592B written
[root@vbox ~]# systemctl restart dnsmasq
[root@vbox ~]# systemctl status dnsmasq
[root@vbox ~]# firewall-cmd --add-service=dhcp
success
[root@vbox ~]# firewall-cmd --runtime-to-permanent
success


> **N'oubliez pas d'enlever la carte NAT et remettre dans le setup initial une fois que vous avez passé votre commande `dnf install`.**

---

## 4. Proof or you're lying

🌞 **Récupérer une IP automatiquement depuis les 3 nodes**
node3> ip dhcp
DDORA IP 10.1.1.47/24 GW 10.1.1.253

node2>ip dhcp
DDORA IP 10.1.1.46/24 GW 10.1.1.253

tp1.1> ip dhcp
DDORA IP 10.1.1.45/24 GW 10.1.1.253


➜ **Wireshark !**

- capture d'un échange DHCP
- l'échange est constitué de 4 messages, échangés entre le client et le serveur DHCP (DORA)

📁[p3_dhcp.pcapng](./p3_dhcp.pcapng)



![DORA](assets/meme/dora.png)

## 5. DHCP lease

> Un bail DHCP ou "DHCP lease" en anglais.  

➜ Quand un serveur DHCP termine un échange DORA avec un client, il enregistre les infos au sujet de ce client dans un fichier.

**On appelle ces infos un "bail DHCP".**

Par exemple il contient l'adresse MAC du client qui a demandé une adresse IP, à quelle heure, une période de validité, ou encore l'adresse IP qui a été proposée à ce client.

🌞 **Bail DHCP**
[root@vbox ~]# cd ..
[root@vbox /]# cat /var/lib/dnsmasq/dnsmasq.leases
1767752708 00:50:79:66:68:00 10.1.1.45 tp1 01:00:50:79:66:68:00
1767753430 00:50:79:66:68:01 10.1.1.46 PC11 01:00:50:79:66:68:01
1767752371 00:50:79:66:68:02 10.1.1.47 VPCS1 01:00:50:79:66:68:02


🌞 **Use `grep`**

- avec un ptit `| grep` bien placé, mettez en évidence les infos concernant spécifiquement notre client

[root@vbox /]# cat /var/lib/dnsmasq/dnsmasq.leases | grep tp1
1767752708 00:50:79:66:68:00 10.1.1.45 tp1 01:00:50:79:66:68:00



