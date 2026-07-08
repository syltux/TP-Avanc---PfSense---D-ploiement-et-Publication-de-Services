# Travaux Pratiques Avancés - PfSense - Déploiement et Publication de Services - Syltux

# Exercices de mise en pratique et réflexion

## Exercice 1 : Concepts Réseau (Théorie)

### Question
Expliquez avec vos propres mots pourquoi le Port Forwarding est une fonction qui dépend du mécanisme de NAT (Network Address Translation) et pourquoi il ne peut pas être géré uniquement par une règle de filtrage (Firewall Rule) classique.

### Réponse

Le port forwarding va au-delà d'une simple règle de filtrage classique: le NAT a un fonctionnement de suivi natif du cycle de vie des paquets (ex: paquet sortant LAN qui revient au WAN) qui implique un suivi et un passage vers la patte extérieure WAN du routeur pour attribuer une IP publique, gérer le suivi et le cycle de vie du paquet et de l'IP privée/publique associée : en DNAT, le port forwarding a lieu avant le filtrage: il est donc impossible d'appliquer une règle puisqu'on ignore l'IP publique par avance mais que le NAT lui gère le cycle de vie des paquets nativement avant de transférer le paquet au parefeu (règles). C'est parce que le NAT est intervenu que le PF peut avoir lieu et que cette règle de parefeu applique l'IP privée en POST-NAT. Le filtrage classique ne sait pas réécrire ou modifier les en-têtes d'un paquet.

Quelques éléments supplémentaires me font penser qu'il est plus logique de rattacher le port forwarding au NAT plutôt qu'à une simple règle de filtrage, toujours dans cette logique du cycle DNAT/SNAT:

- Le NAT permet à plusieurs périphérique de partager une même IP, une règle de filtrage trop rigide paraît difficilement assez souple pour gérer cela sans que cela devienne un calvaire (nombre de règles, trafic entrant/sortant...)

- NAT réduit de ce fait le nombre d'adresses IP nécessaires pour faire circuler les paquets,  une simple règle de fitlrag ne permet à mon sens pas de gérer ça. Chaue dispositif n'a pas besoi ndavir sa prorpe IP unique avec NAT.

- NAT dynamique, statique et PAT: dans ces trois types de configuration NAT, le port forwarding s'insérera dans le cycle de gestion DNAT/SNAT quel qu'il soit alors qu'il faudrait une configuration lorude par règles à refaire pour chaque type de NAT. Cela serait un vrai calvaire.



Source utilisée pour refaire un point sur NAT: https://www.fortinet.com/fr/resources/cyberglossary/network-address-translation




---

## Exercice 2 : Filtrage granulaire sur le LAN

### Question
On souhaite interdire à notre serveur web (192.168.20.100) d'initier des connexions vers un serveur de mise à jour externe spécifique dont l'adresse IP fixe est 203.0.113.80 (pour des raisons de sécurité ou de gel de version).

**1. Sur quelle interface de pfSense devez-vous appliquer cette règle ?**

Firewall/Rules/LAN

**2. Quelle action devez-vous choisir entre Block et Reject pour un réseau local, et pourquoi ?**

J'utiliserai Reject : dans les deux cas, le paquet est rejeté mais reject renvoie une réponse (paquet ICMP port injoignable pour UDP ou TCP RST) alors que pour Block le rejet du paquet est silencieux. Dans un réseau local il est important de pouvoir auditer ce qui se passe vu que les machines du parc sont censées être connues (sauf si BYOD).

**3. Quelle doit être sa position par rapport à la règle générale de sortie du LAN ?**

Elle doit nécessairement être au dessus car sinon elle ne sera ni lue ni appliquée vu que la règle générale de sortie du LAN est un Default allow LAN to any rule et que cette règle renverra toujours true pour tous les paquets qui seront vérifiés par celle-ci (si la règle s'applique à ce paquet n sera toujours vrai).



---

## Exercice 3 : Analyse des logs et des paquets (Diagnostic)

### Question
Dans les logs de pfSense (Status > System Logs > Firewall), quelle est la différence visuelle et comportementale entre un paquet intercepté par une règle Block et un paquet traité par une règle Reject ? Donnez un cas concret d'usage pour chacune de ces deux actions.

Afin d'effectuer cette distinction, une règle de type reject LAN a été créé avec une IP fictive sur l'adresse IP d'origine de la machine client Debian.Dans les logs Pfsense on constate que les block ont un pictogramme avec une croix rouge alors que les reject ont une main jaune.
L'utilisateur a un feedback clair (que ce soit dans le navigateur ou par curl (indique le port 80 couldnt connect to server et le temps en ms)) alors que block est pensé pour ne pas etre verbeux et refuser la connexion en silence (en revanche le degré de détails dans les logs est identique côté administrateur).

En cas concret d'usage le block est à privilégier sur la partie WAN afin de ne donner aucune information aux usagers dont les paquets sont refusés (système silencieux), potentiels assaillants ou non, mais en LAN je'utiliserai de préférence le Reject pour pouvoir analyser la cause et remédier au plus vite.

![alt text](image-5.png)
![alt text](image-6.png)
![alt text](image-7.png)
![alt text](image-8.png)
![alt text](image.png)
![alt text](image-1.png)
![alt text](image-2.png)
![alt text](image-3.png)
![alt text](image-4.png)

On modifie notre règle pour la passer en Block et on refait le test avec le navigateur et curl:

![alt text](image-9.png)
![alt text](image-10.png)
![alt text](image-11.png)
![alt text](image-12.png)
![alt text](image-13.png)
![alt text](image-14.png)
![alt text](image-15.png)
Dans les deux cas, la requête mouline et n'aboutit pas. Au lieu d'une coupure immédiate avec Reject, cela mouline jusqu'au timeout j'ai l'impression en Block.
