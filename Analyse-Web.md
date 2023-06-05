Responsable : HOLSTERS Morgan

Statut de l'étape : Pas commencée / en cours de réalisation / en cours d'évaluation / **validée**

## Besoins techniques 

* Héberger un site de vente en ligne et un site vitrine.
* Une base de données servant à enregistrer les données utilisées sur le site de vente.
* Un serveur web afin de pouvoir afficher ces sites web.
* SOA

## Identification et comparaison des solutions possibles
Sur base des besoins techniques, il y a besoin de 2 sites internet qui n'auront pas un énorme trafic (car vente uniquement en b2b). Un serveur web avec possibilité de modulation pourrait être interessant d'un point de vue évolution pour l'entreprise.
il faut un serveur qui supporte le PHP pour le site de vente.

| critère  | Apache2| NGINX|
|---|---|---|
| **open source**  | oui, et maintenu par la fondation Apache [1]| oui [5]   | 
| **compatible PHP**  | oui, installation en 7 étapes [2]| oui, mais nécessite la manipulation de fichier à la source pour la configuration [6]|
| **supporte un trafic modéré**  | oui, et peut être optimisé  [3]   | oui|
| **difficulté de configuration** | peu d'étapes [4]  | peu d'étapes [7]|


## Choix et justification d'une solution

### site vitrine
* html & css : imposé par le cahier des charges et suffisants pour un prototype

### site de vente en ligne 
*  php : imposé par le cahier des charges 

### base de donnée

* MySQL : imposé par le cahier des charges 

### serveur web

* Apache 2 : Cette technologie étant largement suffisante pour les besoins de cette entreprise en termes de performance et de trafic supporté, notre choix s'est tourné vers elle. 
La facilité de configuration est aussi un grand plus et la documentation étant conséquente, cela aidera aussi pour le troubleshooting de part les scripts d'analyse déjà existant.
En configuration de base, [le nombre de requêtes que Apache2 peut supporter](https://ubiq.co/tech-blog/increase-apache-requests-per-second/#:~:text=By%20default%2C%20Apache%20Request%20limit,per%20second%2C%20without%20any%20modification.) est adéquat avec les besoins de notre client à savoir du b2b et donc un faible trafic



## Schéma du réseau WoodyToys



Les deux sites sont hébergés chacun sur un serveur web dans une conteneur docker dans la DMZ afin d'être accessible depuis l'extérieur de l'entreprise tout en veillant à la sécurité de l'entreprise.

Ces 2 sites vont être accessibles via un nom de domaine gérer par le SOA également présent dans cette DMZ.

## Liste des tâches 

Ex : 
- [ ] trouver l'image docker
- [ ] Installer Docker
- [ ] editer les fichiers de configuration
- [ ] créer la base de données
- [ ] build l'image du serveur web
- [ ] lancer le serveur web
- [ ] Connecter la base de données au serveur web
- [ ] sécuriser le service à l'aide de ufw
- [ ] documenter le service
- [ ] tester

## sources :

* [1] Group, D., 2022. Welcome! - The Apache HTTP Server Project. [online] Httpd.apache.org. Available at: <https://httpd.apache.org/> [Accessed 30 May 2023].
* [2] Php.net. 2022. PHP: Apache 2.x sur les systèmes Unix - Manual. [online] Available at: <https://www.php.net/manual/fr/install.unix.apache2.php> [Accessed 30 May 2023].
* [3] Ubiq BI. 2022. How To Increase Apache Requests Per Second - Ubiq BI. [online] Available at: <https://ubiq.co/tech-blog/increase-apache-requests-per-second/#:~:text=By%20default%2C%20Apache%20Request%20limit,per%20second%2C%20without%20any%20modification.> [Accessed 30 May 2023].
* [4] Ubuntu. 2022. Install and Configure Apache | Ubuntu. [online] Available at: <https://ubuntu.com/tutorials/install-and-configure-apache#1-overview> [Accessed 29 March 2022].
* [5] Fr.wikipedia.org. 2022. NGINX — Wikipédia. [online] Available at: <https://fr.wikipedia.org/wiki/NGINX> [Accessed 30 May 2023].
* [6] Php.net. 2022. PHP: Nginx 1.4.x sur les systèmes Unix - Manual. [online] Available at: <https://www.php.net/manual/fr/install.unix.nginx.php> [Accessed 29 March 2023].
* [7] Ubuntu. 2022. Install and configure Nginx | Ubuntu. [online] Available at: <https://ubuntu.com/tutorials/install-and-configure-nginx#1-overview> [Accessed 30 May 2023].























































