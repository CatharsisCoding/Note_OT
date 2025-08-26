
Operational Technology  (OT):  physique environmment (machine , etc...?)
IT : monde virtuel (data , etc ...)

![[Pasted image 20250726164454.png]]

ICS : industrial control system  ;automation systemes and devices  qui gere  les process industriel
ils monitor et  controle les processus physique d'une industrie (centrifugeuse etc ...)
ics est composer de controlleur ,  sensor , actuators et interface operateur , actionneur

DCS : distributed control system , sous type de ics qui utilise des elements desentralisé ,utilisé pour **gérer automatiquement des processus industriels** en temps réel. C’est un type de ICS où les **contrôleurs sont répartis localement** (près des machines), et travaillent ensemble pour **gérer en temps réel** tout le système. , exemple valve de chlore dans une usine de traitement d'eau qui s'ouvre grace au dcs lorsqu'il remarque que le niveau est bas
imagine tu as un 3 ordi , tu les hardening , tu met des policies , sauf que si tu veux faire ca avec 300 machine c'est dur , donc prend un AD qui va automatisé  et controler tout les machines , un DCS c'est pareil en OT , donc par exemple si j'ai plein de PLC  que l'on va appeler groupe 1 , et que dans le 2eme reacteur on a les meme plc (groupe 1) , et la 3eme reacteur on a aussi besoin de groupe 1 , on va controller les groupe 1 grace au DCS (comme un AD mais le pricincipale car groupe 1 est sous controller par un controlleur egalement different)

scada : supervisory controle and data acquisition : 
gathering , processing and storing  real time data generer par les proccess des operation 
exemple il collecte la temperature , pump speed etc ... , on appelle ca **tag**
- **DCS = automatisation locale et continue (controle des devices complex)** ,
    
- **SCADA = supervision souvent à grande échelle et à distance et moniteur la donnée**
mais les ligne on commencé a devenir flou entre les 2 et scada commence a faire des choses que dcs fait aussi

ICS c'est comme le LAN et scada c'est comme le WAN

![[Pasted image 20250826223711.png]]
![[Pasted image 20250726163018.png]]


Safety instrumented system : ***le plus critique*** en terme de safety dans un system OT
automaticaly detect and respond to dangerous before they can developpe into hazadouz event  (return them into safe state)
reliability is very important so its mesure with  SIL 1-4 (SAFETY integrety levels)

 SIL 1-4 (SAFETY integrety levels):
 ![[Pasted image 20250726163648.png]]


industrial network 
industrial protocal : modbus , profibus , distributed network protocol , ethenet over IP , OPC

zones : is a grouping of asserts that share the same set of cybersecurity requirement
different zone par exemple certain on besoin d'une clearence , officer qui a besoin d'une keycard et public reception area
en OT on peut avoir des zone pour devices , control systems , data historian , engenering workstations IEC 62443 family of standars
cela permet de securisé les zones en fonction de leurs criticité

conduits :  informations needs to flow in and out of theses zone
secure corrigor between zone that share same cybersecurity requiereme to interact and share data 
ils peuvent etre trusted ou non 
trusted conduit : comunication dans la meme zone
untrusted  conduite : zone avec different niveau de securité (donc + de chiffrement , acces control  , monitoring et authentifcation)

perimeter : frontiere qui separe les zone entre elle , c'est ici qu'on implemente les point  de controle cyber ,  firewall , ids , ips 
bonne endroit pour compensé les faiblesse des windows xp

PUEDUE model diagram
![[Pasted image 20250726172055.png]]

**Historian** : est un **serveur spécialisé** qui **enregistre automatiquement** toutes les **données industrielles importantes** au fil du temps.

Bastion : permet de surveiller , enregister et filtré toute les connexions , pour eviter que si un user a été compromis ou lors d'un accident de faire les mauvaise commande par exemple c'est une **passerelle d’accès contrôlé**


**HMI** = **Human-Machine Interface**  : C’est un **écran** (ou logiciel) qui permet à un **humain** (opérateur, technicien...) de **voir ce que fait une machine** et de **la contrôler**.

**PLC** = **Programmable Logic Controller** : Un **PLC**, c’est comme un **cerveau automatisé** qui lit les capteurs et **fait agir les machines**, selon un programme logique, **sans intervention humaine**.

les plc sont soit en run mode  (read only activer par switch ) soit en program mode (read write)
les switch sont souvent verifier et proteger par clé

securising framework standar ot : iec 62443 , nist 882

Best OT security practice
![[Pasted image 20250726174441.png]]

les misconception
![[Pasted image 20250726174707.png]]


field devices : fait des actions et prend des mesures dans le monde physique (motor , pompe , )
![[Pasted image 20250726202112.png]]

![[Pasted image 20250826220747.png]]

ladder logic : 
![[Pasted image 20250826221202.png]]

https://app.plcsimulator.online/
https://www.automationdirect.com/programmable-logic-controllers/plc-training



