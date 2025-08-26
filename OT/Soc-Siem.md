# Cour 1

<span style="color:rgb(192, 0, 0)">SIEM</span> : security information event management
- colecte
- parsing
- correlation
- alerting
- dash reporting

<span style="color:rgb(192, 0, 0)">SOAR</span> :Security, Orchestration, Automation & Response,  application d'orchestration

SOC utilise machine learning

Exam : 2 temps , echantillions de log , <span style="color:rgb(0, 176, 80)">dataiku</span> pour analyse de log faudra apprendre a l'utiliser
analyser et preconiser des  mesures avec un dashboard , log brut
qcm , 10 minute pour 10 questions

question qui vont revenir en cours

<span style="color:rgb(192, 0, 0)">firewall</span> : couche 3 et 4 , c'est une sonde d'un poing A a B 
<span style="color:rgb(192, 0, 0)">Antivirus</span> : telecharger une base de donnée avec les hash des virus , il hash tout les fichiers du pc et il va comparer les hash pour savoir si il y a un virus
<span style="color:rgb(192, 0, 0)">network information </span>: les equipements switch et routeur peuvent remonté les informations du trafic observé
<span style="color:rgb(0, 176, 80)">tcpdump a connaitre</span> 
<span style="color:rgb(192, 0, 0)">ids</span> : base sur une signatures de pattern , signature id , chaque signature a une reference
<span style="color:rgb(192, 0, 0)">application server log</span>:  ip , cookie , http , tout ca donne

ids fait detection , siem fait correlation

<span style="color:rgb(192, 0, 0)">etat de l'art d'une entreprise </span>

GCFA , GSEC bien pour le blue team
ceh ofc ,

<span style="color:rgb(192, 0, 0)">visa enterprise Anssi </span>: <span style="color:rgb(0, 176, 80)">PASSI , PDIS PRIS , pour validé</span>

Loi de programation militaire : 

OIV : operateur d'important vitales  , nucleaire aeronotique , environ 500 ovi , infra critique siiv

niveau de classification : confidentiel defence , secret defense 

<span style="color:rgb(192, 0, 0)">Dns : udp /tcp</span>

<span style="color:rgb(0, 176, 80)">Pour l'exam voir les  derniers grosses attaque des 10 derniers jours</span>

<span style="color:rgb(0, 176, 80)">connaitre les ports :  telnet , ssh , tcp , dhcp , htpp , samba , smb  , dns</span>

# Mail :
smtp : 25
ip serveur mail , sender , recipient
objet, taille
relais messagie , ip server mail , 
ns mx
DMARC DKIM

<span style="color:rgb(0, 176, 80)"><span style="color:rgb(0, 176, 80)"></span></span>hash mail , entete , corps mail
s
<span style="color:rgb(192, 0, 0)">email security</span> : (exemple fireeye)
on compare les hash des mail , des ip/url connu malveillante , des pieces jointes etc ... pour les bannirs ou alerter si dans la base de reputation

serie de mail avec une taille tres proche , on peut se poser la question si il sont pas malveillant , donc je recois un log qu'on envois au siem , 

premier timestamp : date de l'origine
2eme : date arrivé dans le siem
3eme : date interpretation du siem
on prend le timestamp interpretation

<span style="color:rgb(192, 0, 0)">ntp  123 :  port qui gere les timestamp</span> 

anssi detect probleme et demande au OIV un rapport 

# Proxy
Web
http /https : 80 443
https :<span style="color:rgb(192, 0, 0)"> securisé avec certificat : tls 1.3 , ssl 3version</span>

http contient : 
<span style="color:rgb(192, 0, 0)">timestamp | ip | methode | domaine | chemin | user agent  (os+navigateur)| status code | cookie </span>
on peut tracer une machine

xff : TLe champ d'en-tête HTTP X-Forwarded-For est une méthode courante pour identifier l'adresse IP d'origine d'un client se connectant à un serveur Web via un proxy HTTP

internet-> loadbalancer -> serveur web

soc important :
on recois bien l'information , pour bien les analyse puis agir dessus
analyse de malware et donnée good
firewall interne :
isolé partie carte reseau : desactive la carte reseau 
disque originel on doit copier
apt
sandbox pour malware

# Cours 2

time | ip | methode | ua | code | patin | domaine | cookie | referrer (si vide la personne est deja allé sur un site)

web application firewall (WAF) : traiter la donner et savoir cce qu'il se passe derierre
bot manageur : detecter les bot  

<span style="color:rgb(192, 0, 0)">active directory </span>:desactive compte (on peut mettre compte en liste noir  et bloquer<span style="color:rgb(192, 0, 0)"> en source</span> si trop de mail) 

on previent la personne + le manageur qu'on a couper le compte du travailleur suspect

isolation du poste : on bloque le port ethernet , on bloque le port switch / desactivé , on shoot le wlan d'un post et il a plus acces au wifi via l<span style="color:rgb(192, 0, 0)">'AD</span>  , reset mdp

<span style="color:rgb(192, 0, 0)">Un **EDR** (Endpoint Detection and Response) est un outil de cybersécurité qui surveille les appareils (comme les ordinateurs ou téléphones) pour détecter et répondre à des menaces, telles que des attaques informatiques.</span> 

SIEM SOAR EDR OSINT FORENSIQ IDS WAF FW/PROXY ANTIDDOSBOTM TI

IP Registrar registrant

blocaque ip source depuis le WAF

mettre a jour la base de donnée via le siem ingenieur ,
on investig on fait de l'osint et on retrace l'ip
on fait de nouvelle regle exemple signaler les changement de mdp de 22h a 7h

on a recup des log 
on a fait de la normalisation
on a fait une enquete la menace venait de l'app web
priorisé l'incident (si plusieur incident en meme temps mettre des regles)

playbook et soar : pour s'informer lorsque il y a un incident

<span style="color:rgb(0, 176, 80)">MOA OU MOE : </span>

address ip , adress mac , mail , hash , nom de domaine

ip detect par : firewall , waf , anti ddos
email detect : serveur mail , email security
hash : av/epp , edr
domaine : proxy
emac : ad
<span style="color:rgb(0, 176, 80)">mips</span> : Threat inteligence

<span style="color:rgb(0, 176, 80)">misp</span> <-- <span style="color:rgb(0, 176, 80)">siem</span> --> <span style="color:rgb(0, 176, 80)">SOAR</span> 

pour avoir les info user+hostname + habilitation c'est via le <span style="color:rgb(0, 176, 80)">ldap</span> 

si un incident est declarer sur un utilisateur pour la premiere fois ca va dans le SIEM 
si une 2eme fois il seras dans le MISP

<span style="color:rgb(192, 0, 0)">SOAR</span> : automatisationet orchestration de reponse en cyber , 
<span style="color:rgb(192, 0, 0)">Security Orchestration , Automation and Response</span> 
detecter, trier , repondre , gerer les priorités

![[Pasted image 20241114151715.png]]


![[Pasted image 20241114140123.png]]

<span style="color:rgb(0, 176, 80)">attaque persistant (APT):</span> 
des equipes apt connue : <span style="color:rgb(0, 176, 80)">stuxnet , lazarus , notpetya ,Lazarus ,wanna cry  </span> 

<span style="color:rgb(0, 176, 80)">heartbleed , shellshock , meltdown , spectre , log4j </span> 
<span style="color:rgb(0, 176, 80)">xss</span> 
<span style="color:rgb(0, 176, 80)">Ryuk</span> 

<span style="color:rgb(192, 0, 0)">fiche radar : </span>![[Pasted image 20241114142409.png]]

<span style="color:rgb(0, 176, 80)">event code ad</span> 
<span style="color:rgb(192, 0, 0)">WAF : </span>  on donne les clé ssl a la societe qui gere le waf , sauf que  c'est pas bien car on donne a israel , deplus il faut ajouter <span style="color:rgb(0, 176, 80)">un anti ddos</span> couche 3-4 + un loadblalncer  et un waf devant l'appli web pour qui est le flux dechiffer avec ssl par le loadbalancer
<span style="color:rgb(0, 176, 80)">water torture</span> waf
rate limiting (1000 requet par seconde par exemple) pour que le waf puisse tout analyser
![[Pasted image 20241114154145.png]]

mod1: ip registrant
mod 2 : volumetric 
mod3 : comportement 
mod 4 "" + catpcha

<span style="color:rgb(255, 255, 0)">anti ddos , bot manage , waf , lb , firewall :  couche 3-4</span>
<span style="color:rgb(255, 255, 0)">bot m , waf sur le loadbalancer </span>

sonde anssi sur les firewall , on vois que sur la couche 6 car couche 7 securisé (ie : ils savent pas le domaine mais ils connaissent l'ip , le port etc ...)

<span style="color:rgb(192, 0, 0)">PLP</span> : vert , rouge , etc... temps de reponse pour l'injonction de l'anssi

siem peut nous donner : 
time, @mac, @ipsrc, @ipdst , heureconnection, heuredeconnection ,heureprecedenteconnection , reseauxconnection

dans les log dans l'addresse ip destination est celle de la gateway car il essaye de ce connecté a la gateway de la borne wifi

dans les log arp on a @mac et l'hostname

l'ad en bloquant la carte ethernet ou grace a l'edr

log arp : @m

<span style="color:rgb(0, 176, 80)">log proxy</span>  : temp , ip source , ip destination, domaine

<span style="color:rgb(0, 176, 80)">shodan</span>  : on peut chercher les certificat des ip

on bloque le nom de domaine dans le proxy

misp met a jour le siem

<span style="color:rgb(0, 176, 80)">les tlp tres tres critique interdit d'aller voir l'ip direct sur internet car on peut divulger l'information qu'on est attaqué très grave</span> 

<span style="color:rgb(0, 176, 80)">telemetry edr ?</span> log edr on peut savoir si une cle usb c'est branchéj

<span style="color:rgb(255, 255, 0)">ticket incident : numero , titre , type d'incident et severité (mineur moyen fort critique)</span>

<span style="color:rgb(255, 255, 0)">partie analyse :</span>

<span style="color:rgb(255, 255, 0)">recomandation : reset un mdp , bannir une ip j'ai isolé le post</span> 

<span style="color:rgb(255, 255, 0)"></span>
<span style="color:rgb(255, 255, 0)">dashboard : dataiku (ou splunk)</span> 

<span style="color:rgb(192, 0, 0)">demandé au autre</span>

# firewall
peut laisser passer le trafic ou l'arrete
couche 3-4
peut optimiser le perf du reseau

firewall stateful (a etat) vs dual stack (ipv4 ipv6)
translation d'address et de port nat et pat
authentification des utilisation
log
gestion des liens wan
gestion des vpn site a sites
gestion des acces noamde vpn ssl
gestion de la qualité de service
gestion des fonctionnalité de protection avancé contre les menace
inspection ssl
controleur wifi et switch

### - perfomance
nombre d'interface firewall , 10 40 ou 100 GE;
latence
nombrfe de session par seconde 
interface d'acces

<span style="color:rgb(0, 176, 80)">### -Regle basique firewall</span>
<span style="color:rgb(255, 255, 0)">: numero de regle , nom , source , destination , service , action , track , install on</span>
exemple 
streath , not corporate-internal , gw-group , any , drop, alert , policy targets
voir s

### zone
zone externe : internet
zone interne : reseau local
dmz : zone ou les serveur ne peuvent pas communiquer avec le reseau local
ex : internat a acees a la dmz et le reseau local a acces a la dmz
zone admi : plus securisé on va mettre un firewall en plus , la techno du firewall doit etre differente de la dmz
l'ad : ce trouve dans la zone interne mais egalement proteger car on veut pa

on envoie les logs les plus securisé au moins securisé

<span style="color:rgb(192, 0, 0)">collecteur de log </span>: evite de faire plein de regle pour chaque log que l'on recoit et pour que l'on puisse envoyé de maniere safe au siem

<span style="color:rgb(255, 255, 0)">rfc 1918</span>


### inspection statefull vs stateless
statefull :permet d'appliquer des regles par session (plus performant)
stateless :permet d'appliquer des regles par paqiet

# PAS 
passerelle acces securise : c'est quand y'a 2 firewall
<span style="color:rgb(192, 0, 0)">protocol pour envoyé des log : syslog chiffré avec tls</span> 

# acces nomade
objectif : donner acces au tuilisateur de se connecter au reseau tout en ayant de la mobilité
- authentification forte mfa
- controle d'acces

# vpn 
<span style="color:rgb(255, 255, 0)">VPN: PERMET DE FOURNIR UN ACCES SECURISÉ AU RESEAU DE L'ENTERPRISE AU NOAMDE 
INTERNET KEY EXHANHEE  IKE : protocol de gestion de clé utilisé par le tunnel vpn 
, IPSEC ,  cilyication 
</span>

# LAN to LAN
a chiffre pour b 
tunnell vpn
b dechiffre donnée
eviter de portes des ids sur les firewall
eviter de parameter les vpn sur les firewall
priviligier les parefu physique

# Proxy 
C'est une sonde (du reseau interne vers internet )
il se base sur du flux web couche 7 (http https)
Un <span style="color:rgb(192, 0, 0)">**proxy**</span> est un intermédiaire entre un utilisateur et un service, qui relaie les requêtes pour améliorer la sécurité, la confidentialité ou le contrôle des accès.

<span style="color:rgb(0, 176, 80)">syslog </span>  : udp , tcp et tls pour pas les envoyer en claire
https://www.youtube.com/watch?v=hExRDVZHhig

collecteur lié au certificat racine
<span style="color:rgb(192, 0, 0)">TLS rfc 2246 </span>: permet de donne les bases d'un protocole

antimalware / antivirsu
threat intelgience 
base de donnée utilisateur ldap (radius)
Plotique de securité via les regles
protocoles application

filtrage url : par liste de blocage , filtrage par categorie , filtrage pas categorie 
filtrage des types de media (atention visio conference)
filtrage des applications (exemple telecharger une kali)
user agent NAVIGATEUR (comme ce connus pour etre utiliser par les pentester) 

<span style="color:rgb(192, 0, 0)">status code</span> 
<span style="color:rgb(192, 0, 0)">1xx requete en cours de traitremen</span>
<span style="color:rgb(192, 0, 0)">2xx La requête a été traitée avec succès.</span>
<span style="color:rgb(192, 0, 0)">3xx Le client doit effectuer une action supplémentaire pour compléter la requête.</span>
<span style="color:rgb(192, 0, 0)">4xx Erreurs côté client</span>
<span style="color:rgb(192, 0, 0)">5xx : Erreurs côté serveur</span>

wg = web gateway (proxy)

# IDS
Ids : il inspect le flux , log l'evenementiel,sonde qui scan tout le traffic
tunning : gestion de faux positif (mise a jour dez base de signature , firmware,  ajout ou modification de l'inspection d'un flux)
audit : evaluer le delta entre la strat ede supervision en place dans les songes
performance : suveillance de la vitesse des processeur , perte de paquets 
mise à jour : 

<span style="color:rgb(192, 0, 0)">1)sniffing </span>
<span style="color:rgb(192, 0, 0)">2)preprocesseur</span>
<span style="color:rgb(192, 0, 0)">3)parsin /analyse de paquet</span>
<span style="color:rgb(192, 0, 0)">4)moteur de detection</span>
<span style="color:rgb(192, 0, 0)">5)alerting</span>
<span style="color:rgb(192, 0, 0)">6)logging</span>

ou on place l'ids

<span style="color:rgb(192, 0, 0)">Passive</span> : Observe et analyse le trafic sans intervenir (IDS classique).
<span style="color:rgb(192, 0, 0)">Inline : </span>Contrôle le trafic, peut bloquer ou modifier les données en temps réel (comme un IPS).

[1:990:1]
préprocesseur (alerte que l'on fait en premier , la priorité si tu preferes , on met a 1 souvent)
<span style="color:rgb(192, 0, 0)">SID</span> : préprocesseur ici 1 (traiter en priorité),signature id ici 990 (<span style="color:rgb(192, 0, 0)">contexte</span>) , numero de version ici 1, 

il veut juste de la sonde umbrella a la sonde focus 
pas workstation vers pc

<span style="color:rgb(192, 0, 0)">LPM : loi de programation militaire</span> 

log
<span style="color:rgb(192, 0, 0)">3 mode ids :  

- inspecter 

- logging (il fait rien)

- alerte (il se met en mode alerte)</span> 
log en tcp ?
|28| = parenthese "("

ids on telecharge une base de signature
<span style="color:rgb(192, 0, 0)"> une base de signature (balanced= intrusion, security  = malware, connectivity = flux)</span>
metadata policy banlanced-ipd drop

regle ids : - action -protocole -ip et port source direcion ip

action : 
- alerte
- log
- activ
- dynamic
- pass
- drop
- reject
- sdrop
## metadata : 
- general
- payload
- non-payload (flow = lié a une session)

SID < 100 reservé a Snort
SID > 100 signature publiée
SID > 1M signature custom

msg:
sid
gid
rev
reference
classtype
priority : qui va jusqu'a 4 (the lowest)
metadata :

-------
option regle :
offset : nombre de byte du debut
depth: nombre byte du paquet offset
distance : nombre byte entra la correspondance  precedent
within : le nombre de byte depuis la precedente correspondace
fast pattern :
pcre: expression refuliere


# LOG
toute les machine genere des logs
les logs ne sont pas forcement standardiés
priviliier la qualité a la quantité
## collecteur
installer un serveru
parametrer le ssh
definition du service <span style="color:rgb(0, 176, 80)">syslog PORT 514 en UDP , tcp port 6514</span>
## source de log
configurer les fichiers syslog.conf pour definir format log et le  serveur qui va collecter les log
logrotate.conf
## log windows
evtx : windows xml event log : format binaire permattant de parser les propriété (500)
event log windosnt ont des identifiant uniques (id) classé par type  : <span style="color:rgb(192, 0, 0)"> 3 type de logs : securité , systeme , application </span>
log windows sys32/winevent/log

## gestion des comptes
supervision des compte utilisateur de groupe et des machines
suveillanc edes changement : compte administrateur de domaine , groupe applicatf , des compte utilisateur
##  gestion des authentification
les authentification reussi ou echec
surveillance des authentifications : compte bloqué , comptel ié a un incident , compte

# types d'OS
client tablette , portable , poste fixe
serveur : web , mail , dns , gateway , vpn etc
embarqué : iot
## domaine vs workgroup
les poste qui partagent une information ou une communication appartiennet un domaine dans un controleur de domaine ou un workgroup (poste en mode standalone)
## workgroup
non lié a un controleur de domaine
utilisateur et groupe local a une machine avec aucun droite sur une autre machine
definition des acces et des privilege seulemenbt au utilisateur et groupe locaux 
coup de deploiement faible (moins de 50 machine)
limite la propagation lors de l'infection

## controleur de domain
serveur permettant de gerer l'ad (ad gere l'ensemble des comptes sur plusieur poste ie je peux me connecte sur n'importe quel poste de l'entreprise avec un seul compte)
l'ad = database
gere les privilege permission , acces au ressource etc ...
LDAP

## Kerberos
l'ad contient toute les clé du kerberos
<span style="color:rgb(0, 176, 80)">RFC 4120</span> 
envoie dse tiket chifre forward u ticket pour asses au serveur

## golden ticket

mimikats permet de creer des ticcket kerberos issus des cles volé d'un ad
l'attaquant peut alors acceder a ni'mporte quel machine et installer des backdoor , malwware etc ...

## group policy 
politique de mot de passe , gestion de compte
politique kerberos
parametrage des evenement windwos
lancement de script ouverture session 
gestion des registe
gestion des navigateurs

## ntfs 
systeme de fichier windows par defaut
bitlocker permet de chiffre
compression 
volume

# EDR 

detection basée sur la coolect d'evenement
fichier consulté
preocessus executié
ecriture dans les registres
connxtion reseau
jounaus systeme

## fonctionalité 
analyse comportementale des données collectées
detection en temps reel
application de nouvelle regle sur d'anciennes données

## regle siem
detection d'une utilisation abusive d'un service ou d'un application
identification des applications sur la machine
alerting suite a la detection de menaces

## score de risque
Impact évalué a la suite d'une detection
- gravité : possibles dommages sur l'envirtonnement
-  degré de confiance : probabilité que la detection soit averé
## investigation
recuperation:
fichier suspect , historique powershell , journaux window , mft , clé registre

## expression reguliere
<span style="color:rgb(0, 176, 80)"> Voir REGEX</span>
## Journaux windows : 
event code 4624 : succesful logon
4624
logon type
logon session events
4771 : pas normal qu'un truc automatisé failed authentificatio (kerberps ^reaithentification failed)
kerberos failure codes
logon failure codes

## MFT 
Base qui repretoir l'ensemble des fichiers
tel fichier , tel nom tel date avec cete permission et la taille
2 copies de mft sont stockées

# SIEM
## Flow
- Netflow ou IPFIX: 
 - facilité la reponse a incident , indique l'etat de la situation reduit le cout de la suiveillanc ereseau faicilité la detection d'attaque
- collecte le tratic reseai et la qualité de service

Defense en profontdeur
DMZ
MIDDELWARE
SYSTEME INTERNE (BASE DE DONNÉE)
un firewall separe les differentes zones

<span style="color:rgb(0, 176, 80)">2 firewall entre 2 SI = passerelle acces securisé PAS</span>

splunk , qradar , arcsight , alienvault

