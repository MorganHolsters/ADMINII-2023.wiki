# Summary CDC
* Client : WoodyToys (jouets), Travail en B2B
* Besoin : Conception, validsation, securisation sur base de containeurs
* Respecter le developpement durable dans les analyses et le choix 

## Structure de l'entreprise
Atelier, hangar, bureau directeur, bureau (comptables, commerciaux, secretaire)
Wifi permet aux employés d’utiliser des appareils portables

![image](https://user-images.githubusercontent.com/64076952/218427140-be5d1b66-c489-49c2-b1c1-7b8853e6a519.png)

## Pulic cible / utilisateurs
* Les employés de l’entreprise, utilisateurs des services internes
* Les clients de l’entreprise, via le site web public
* Les revendeurs des produits de l’entreprise (clients B2B)
En ce qui concerne le prototype, il est destiné à deux personnes en particulier :
* Mr Delfosse, CEO de l’entreprise, qui doit valider l’adéquation des
services sur base du prototype du point de vue fonctionnel
* Mr Cooper, présenté plus haut, qui, en cas de validation d’un prototype, sera chargé de la mise en oeuvre des configurations produites
sur base de la documentation produite par les prestataires de l’Ephec.

##  Demandes fonctionnelles
* Hébergement distant
> * adressage, sécurisation des accès via VPN, ...
* Services internes
> DNS, modelisation poste clients (client mail, explorateur), controle du trafic web
* Web
Objectif : Site web simplifie, tester les acces DB et controle d'acces site web
> Public : HTML CSS www.woodytoys.be portail Web public présentant ses produits

> B2B : PHP/Mysql - DB commune - b2b.woodytoys.be réservé aux revendeurs
> ERP : PHP/mysql - DB commune - Gestion interne
* Mail
> 1 adresse mail / employées (nom.prenom@woodytoys.be), generic : contact(fw secretariat) + b2b (fw commercial). Envoyes a l'aide dun client mail classique (lourd, pas de webmail) en deplacement ou au bureau

## Fonctionnalites supplementaires
Si le temps disponible le permet, le client souhaite également explorer différentes possibilités, et si possible les implémenter dans le prototype :  
* La possibilité de déployer automatiquement l’entièreté de l’infrastructure (containers et hôtes éventuels) sur base de fichiers de configuration (par ex. avec l’outil Ansible)
* Un système de gestion de fichiers partagés, fournissant des répertoires
personnels et des répertoires partagés accessibles depuis l’explorateur
de fichiers natif des postes clients.
* un système d’annuaire type LDAP
* Un service de téléphonie sur IP
* un système centralisé de monitoring de l’infrastructure
