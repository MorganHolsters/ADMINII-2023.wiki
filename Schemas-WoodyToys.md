# Schema logique

## Schema
![Schema logique WoodyToys](https://user-images.githubusercontent.com/64076952/224288868-2209d93c-729c-49d2-b92a-2911bce38933.png)

## Explication schema logique
### DMZ
Une DMZ (zone démilitarisée) est une zone de sécurité située entre le réseau interne d'une organisation et Internet. Elle est conçue pour héberger les serveurs accessibles depuis l'extérieur, tels que les serveurs Web, les serveurs mail, les serveurs DNS externe, les serveurs FTP, etc.

L'un des principaux avantages de l'utilisation d'une DMZ est qu'elle permet de séparer les serveurs accessibles depuis Internet de ceux situés dans le réseau interne de l'organisation. Cela réduit le risque d'attaques provenant d'Internet qui pourraient compromettre la sécurité des ressources critiques de l'entreprise.

En plaçant les serveurs accessibles depuis Internet dans la DMZ, nous pouvons appliquer des règles de sécurité plus strictes pour les protéger. Par exemple, ils peuvent limiter les ports réseau ouverts, restreindre l'accès par adresse IP, installer des pare-feux et dessus des systèmes de détection d'intrusion pour protéger ces serveurs.

En outre, la DMZ permet également de réduire le risque de propagation de malwares ou de virus sur le réseau interne de l'organisation. Si un serveur dans la DMZ est compromis, il n'a pas d'accès direct aux ressources internes de l'entreprise, ce qui limite les dommages potentiels.

En somme, l'utilisation d'une DMZ est un élément clé d'une stratégie de sécurité informatique robuste, permettant de protéger les ressources critiques de l'entreprise et de réduire les risques d'attaques malveillantes en provenance d'Internet. De ce fait, tout les serveurs qui seront accessible depuis internet serons placé dans la zone DMZ.

Le serveur SOA externe est responsable de la gestion de la zone DNS pour l'entreprise, ce qui signifie qu'il est chargé de répondre aux requêtes DNS qui sont envoyées depuis Internet. En déplaçant ce serveur dans une DMZ, l'entreprise peut limiter l'exposition des autres serveurs de l'entreprise aux attaques qui visent à perturber ou à bloquer les requêtes DNS. Le SOA externe contiendra dans un fichier zone, toutes les informations pour pouvoir joindre les services mise en place dans l'entreprise et accessible depuis internet. Dedans on retrouvera les informations pour le serveur mail et web. LE port 5 serait ouvert en TCP / UDP pour pouvoir repondre au requetes.

Le serveur mail IMAP/SMTP est un serveur de messagerie électronique qui gère les protocoles d'envoi et de réception de mails. Il permet de stocker les mails sur un serveur distant et de les synchroniser entre différents clients. Les ports 993 (SSL) et 465 (TLS/STARTTLS) seront ouvert pour pouvoir recevoir et émettre des mails.

Un serveur web est un serveur qui héberge des sites web et fournit des pages web aux navigateurs web. Le port 443 est ouvert pour permettre la communication sécurisée via HTTPS, qui chiffre les données échangées entre le serveur web et le navigateur pour protéger la confidentialité et l'intégrité des données.

### Trusted zone

Une trusted zone est une zone du réseau interne qui est accessible uniquement aux utilisateurs autorisés, généralement via un VPN, pare-feu, ou en etant connecter au LAN. On y place une DNS interne pour gérer les noms de domaine internes et éviter les requêtes DNS sur l'Internet public. Le serveur web ERP est placé dans cette zone pour limiter l'exposition aux attaques externes et garantir la sécurité de l'application ERP qui contient des données sensibles de l'entreprise.

### DB zone
Un serveur de base de données (DB) est un logiciel qui gère le stockage, la gestion et la récupération des données dans une DB. On sépare la DB dans une zone à part des autres serveurs dans un schéma réseau logique pour des raisons de sécurité et de performance. En isolant DB, on peut restreindre l'accès aux données sensibles de l'entreprise à des utilisateurs autorisés. De plus, cela permet de mieux gérer les ressources et la charge du serveur de base de données en évitant les interférences avec d'autres applications ou services exécutés sur les autres serveurs. Dans notre cas ce sera un ERP uniquement accessible en local qui accedera a la base de donnée.

### LAN

Nous avons decider de crée un VLAN par département pour des raisons de sécurité, de gestion de réseau et de performances. En séparant les départements en VLAN distincts, on peut limiter l'accès aux ressources réseau et éviter les interférences entre les utilisateurs de différents départements. Cela permet également de simplifier la gestion de réseau, en permettant aux administrateurs de répartir les ressources de manière plus efficace et de surveiller le trafic réseau de chaque département. Enfin, cela peut améliorer les performances réseau en réduisant le trafic et la charge sur le réseau.

## Plan d'adressage
* Les gateway de chaque sous reseau seront en .1.
* Les DNS seront toujours entre 2 et 9 peut importe le sous reseau. 
* Les serveur mail seront toujours entre 10 et 19 peut importe le sous reseau. 
* Les serbeurs web seront toujours entre 100 et 119 peut importe le sous reseau. 
* Les DB seront toujours entre 90 et 99 peut importe le sous reseau.
### DMZ
Nous avons configuré le réseau 192.168.100.0/24 pour la DMZ. 
* Le SOA externe utilise l'adresse IP .2 
* Le serveur mail utilise l'adresse IP .10 
* Le serveur web utilise l'adresse IP .100 

### Trusted Zone
Nous avons configuré le réseau 10.0.100.0/24 pour la Trusted Zone. 
* Le DNS interne utilise l'adresse IP .2 
* Le serveur web utilise l'adresse IP .100 

### Trusted Zone
Nous avons configuré le réseau 172.16.100.0/24 pour la Trusted Zone. 
* Le serveur DB utilise l'adresse IP .90

### Trusted Zone
Nous avons configuré le réseau 10.0.x.0/24 pour la Trusted Zone (X etant l'id du VLAN). 
* Le VLAN 'management' est le : 2
* Le VLAN 'reception' est le : 3
* Le VLAN 'marketing' est le : 4
* Le VLAN 'accounting' est le : 5
* Le VLAN 'warehouse' est le : 6
* Le VLAN 'workshop' est le : 7

# Schéma VPS
![Schema VPS](https://user-images.githubusercontent.com/64076952/224387945-468d9488-d82e-4928-b289-6dc92cd38a69.png)

## Explication schéma VPS
le schéma représente comment les conteneurs Docker sont configurés sur le VPS (Virtual Private Server). Les Docker networks sont utilisés pour isoler les conteneurs dans différents réseaux. Chaque conteneur est connecté à un réseau pour simuler les postes utilisateurs. Ainsi, chaque conteneur peut interagir avec les autres conteneurs connectés au même réseau, mais ne peut pas communiquer avec ceux connectés à d'autres réseaux, sauf s'il est connecté à tous les réseaux pour permettre le routage. Cette configuration permet d'isoler les services et applications dans des environnements distincts pour une sécurité et une stabilité accrues. De plus, cette configuration facilite le déploiement de nouvelles applications ou mises à jour, car chaque application est isolée dans son propre conteneur. Enfin, cette architecture peut améliorer les performances et la flexibilité en permettant aux développeurs de tester et de déployer des applications sur différents environnements de manière isolée et sécurisée.
