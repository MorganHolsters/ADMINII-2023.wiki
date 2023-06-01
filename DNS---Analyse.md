# Analyse du service SOA EXT

Responsable : HOLSTERS Morgan

Statut de l'étape : 
***


## Besoins techniques 
- Il faut un Start Of Authority Externe  
  * Celui-ci sert à rediriger les requêtes externes vers le bon service, par exemple rediriger les business qui demandent la page B2B.woody.ephec2022.fr vers 37.19.9.121

## Identification et comparaison des solutions possibles

| Nom| Authoritative| Recursive| IPv6| Free | Easy? (Subjective)|  
| --- | --- |--- | --- |--- | --- |
|Bind9[1]| :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
|MaraDNS[2]| :white_check_mark: | &#9746; | &#9746; | :white_check_mark: | :white_check_mark: |
|DNSmasq[3]| &#9746; | &#9746; | &#9746; | :white_check_mark: | :white_check_mark: | :white_check_mark: |
|PowerDNS[4]| :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |

### Sources
*1. NS1. 2022. BIND DNS: Pros, Cons and Alternatives. [online] Available at: <https://ns1.com/resources/bind-dns-pros-cons-and-alternatives> [Accessed 22 March 2022].  
*2. Danchev, D., 2022. How OpenDNS, PowerDNS and MaraDNS remained unaffected by the DNS cache poisoning vulnerability | ZDNet. [online] ZDNet. Available at: <https://www.zdnet.com/article/how-opendns-powerdns-and-maradns-remained-unaffected-by-the-dns-cache-poisoning-vulnerability/> [Accessed 22 March 2022].  
*3. En.wikipedia.org. 2022. Comparison of DNS server software - Wikipedia. [online] Available at: <https://en.wikipedia.org/wiki/Comparison_of_DNS_server_software> [Accessed 22 March 2022].  
*4. Powerdns.com. 2022. Welcome to PowerDNS. [online] Available at: <https://www.powerdns.com/documentation.html> [Accessed 22 March 2022].  

## Choix et justification d'une solution
Parmi les candidats identifiés plus haut, nous avons choisi d'utiliser BIND9 comme résolveur et SOA. Il est assez ancien, mais cela reste l'un des DNS open source les plus utiliser à l'échelle mondiale. Son ancienneté est également son avantage, la documentation de ce service est extensive et les forums sont remplis d'aide qui s'avèrera utile lors de la configuration. Son concurrent étant powerDNS j'ai choisi BIND9 car c'était le service utilisé lors du projet de l'année passer, j'ai donc beaucoup d'expérience en debug et configuration pour celui-ci.

## Schéma du réseau WoodyToys

## Liste des tâches

Présentation des tâches à effectuer pour configurer le service.  

- [x] installer Docker
- [x] créé Dockerfile
- [x] créé le fichier configuration named.conf
- [x] créé fichier de zone l1-1.ephec-ti.be
- [x] Build l'image à partir du Dockerfile
- [x] Run l'image avec les paramètres : `-d --name=SOAext --restart=always --publish 53:53/udp --publish 53:53/tcp --publish 127.0.0.1:953:953/tcp --volume /etc/bind --volume /var/cache/bind --volume /var/lib/bind --volume /var/log bind9:SOAext`
- [x] Encoder les RR:  `woody IN NS  ns.woody.ephec2022.fr.  
ns.woody.ephec2022.fr. IN A  37.19.9.121`
- [x] Tester avec un dig