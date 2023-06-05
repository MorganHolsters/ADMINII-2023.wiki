Responsable : HOLSTERS Morgan

Statut de l'étape : 
Validé

## Besoins techniques 

* Serveur SMTP, pour le serveur d'envois de mail sortant.[2]
* Serveur POP/IMAP, protocole de messagerie qui permet de lire, stocker et effacer ses messages comme s’ils étaient présents de manière locale sur son appareil quand il réellement stocké sur un serveur de messagerie.[1]

## Identification et comparaison des solutions possibles
### Comparaison SMTP [1]

|SERVICE|Gratuit|Authentification|SPF|DKIM|DMARC|Spamtraps|Antispam|
|-------------|-------------|-------------|-------------|-------------|-------------|-------------|-------------|
|PostFix|:heavy_check_mark:|G2, GSSAPI, GSS-SPNEGO, KERBEROS_V4, NTLM, OTP, PASSDSS, SCRAM, SRP |:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|--|
|SendMail|:heavy_check_mark:|G2, GSSAPI, GSS-SPNEGO, KERBEROS_V4, NTLM, OTP, PASSDSS, SCRAM, SRP, X.509 PKI auth via STARTTLS and EXTERNAL|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark: + spamassasin inclus|
|Exim|:heavy_check_mark:|G2 ,GSSAPI, GSS-SPNEGO, KERBEROS_V4, NTLM, OTP, PASSDSS, SCRAM, SRP, SPA, Dovecot SASL, GNU SAS, Heimdal GSSAPI|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark: + spamassasin inclus|

Les trois serveurs MTA semblent relativement égaux en termes d'outils et de protocoles mis à disposition [2]. Exim offre la possibilité d'utiliser cPanel et se distingue par sa flexibilité en termes d'évolutivité. De plus, Exim possède un langage de scripting dédié au traitement des e-mails. Cependant, Exim est extrêmement complexe et lent lors des opérations effectuées sur les files d'attente de mails [2]. Néanmoins, il est très performant pour les tâches complexes.

En ce qui concerne SendMail, il est considéré comme un serveur populaire sur les plateformes Linux [3]. Cependant, il présente de nombreuses limitations par rapport aux autres services. En raison d'une implémentation difficile et d'un niveau de sécurité inférieur à la normale, nous ne le prendrons pas en compte pour nos services. L'un des seuls avantages que nous voyons avec ce service est qu'il est préinstallé sur de nombreux systèmes Linux [3].

Bien que Exim soit le plus configurable des trois, Postfix est le plus sécurisé tout en offrant un grand niveau de flexibilité et de facilité d'administration. De plus, Postfix est également plus facile à mettre en place que Exim. En termes de fiabilité, Exim et Postfix sont à égalité [2].

### Comparaison POP-IMAP [6]

| Service | Gratuit | Antispam / Greyfiltering [5] | Certificat | panel | Portabilité| supporte Postfix/Exim| Stockage mails | Stockage utilisateurs |
| -------------  | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | 
| Dovecot [10] | :heavy_check_mark: | Compatible with spamassasin   | STARTTLS, SSL/TLS| - | :white_check_mark: roundcube | :heavy_check_mark: | on-site or DB | on-site or DB | 
| Zimbra | :white_check_mark: on older version |Antivirus / Antispam integré | SSL SNI | :heavy_check_mark: | Web / Mobile| :heavy_check_mark: [7] | on-server [8] | on-server [8] | 
| iRedMail [4] | :heavy_check_mark: | :heavy_check_mark: | TLS/SSL | :heavy_check_mark: | Web | :white_check_mark: not native | Backend DB | Backend DB | 
| Modoboa [4]| :heavy_check_mark: | :heavy_check_mark: | Let's encrypt | :white_check_mark: | Web | :heavy_check_mark:  | on-server [9] | on-server [9] | 


## Choix et justification d'une solution

Pour le serveur SMTP, nous avons choisi de prendre Postfix. Le choix entre Exim et Postfix a été basé sur notre familiarité avec Postfix et sur le fait que c'est la solution la plus sécurisée des deux.

En ce qui concerne le serveur IMAP, nous avons opté pour Dovecot. Il offre la possibilité de stocker les utilisateurs et les e-mails soit dans le backend (base de données), soit localement sur le serveur. Bien qu'il ne soit pas inclus de base, nous pouvons facilement installer SpamAssassin nous-mêmes. En ce qui concerne les performances du serveur, il existe plusieurs optimisations à effectuer qui permettront de le rendre plus performant que tous les autres choix.[11]


## Schéma du réseau WoodyToys



Nous avons mis le service web dans la DMZ car elle aura un accès constant avec le monde externe, le service requière donc une isolation de l'intranet


## Liste des tâches [5]

[] Domain is forwarding to your server  
[] Configure and identify your FQDN  
[] SSL certificat  
[] Configure postfix  
[] configure Dovecot  
[x] Create Dockerfiles   
[] 

## Sources
* [1] Plesky, E., 2021. Which MTA is Best? Postfix vs Sendmail vs Exim. [online] Plesk. Available at: <https://www.plesk.com/blog/various/postfix-vs-sendmail-vs-exim/> [Accessed 30 May 2023].
* [2] Yung, Z., 2019. Postfix vs Sendmail vs Exim - Choosing MTA | Mailtrap. [online] Mailtrap. Available at: <https://mailtrap.io/blog/postfix-sendmail-exim/> [Accessed 30 May 2023].
* [3] Kili, A., 2022. 7 Best Mail Transfer Agents (MTA’s) for Linux. [online] Tecmint.com. Available at: <https://www.tecmint.com/best-mail-transfer-agents-mta-for-linux/> [Accessed 30 May 2023].
* [4] Gite, V., 2020. 3 Awesome Complete Open Source Mail Servers Solutions For Linux and UNIX servers. [online] cyberciti. Available at: <https://www.cyberciti.biz/open-source/awesome-complete-open-source-mail-servers-solutions-for-linux-unix/> [Accessed 30 May 2023].
* [5] SendPulse. 2022. What is Email Greylisting: Definition, Tips - Definition | SendPulse. [online] Available at: <https://sendpulse.com/support/glossary/grey-lists> [Accessed 30 May 2023].
* [6] Team, H., Maurya, R., Team, H., Team, H. and Maurya, R., 2022. 12 Best Free Opensource Mail Server Software 2022. [online] H2S Media. Available at: <https://www.how2shout.com/tools/best-free-opensource-mail-server-software.html> [Accessed 30 May 2023].
* [7] Zimbra.github.io. 2022. Zimbra Collaboration Administrator Guide. [online] Available at: <https://zimbra.github.io/zimbra-9/adminguide.html> [Accessed 30 May 2023].
* [8] Wiki.zimbra.com. 2022. Zimbra Server - Zimbra :: Tech Center. [online] Available at: <https://wiki.zimbra.com/wiki/Zimbra_Server> [Accessed 30 May 2023].
* [9] Modoboa Documentation, 2022. [online] Buildmedia.readthedocs.org. Available at: <https://buildmedia.readthedocs.org/media/pdf/modoboa/latest/modoboa.pdf> [Accessed 30 May 2023].
* [10] Dovecot Documentation, 2022. Dovecot v2.x. [online] Dovecot.org. Available at: <https://www.dovecot.org/documentation/> [Accessed 30 May 2023].
* [11] Doc.dovecot.org. 2022. Login processes — Dovecot documentation. [online] Available at: <https://doc.dovecot.org/admin_manual/login_processes/> [Accessed 30 May 2023].
* [] Redaction, L., 2022. IMAP (Internet Message Access Protocol) : définition, traduction. [online] Journaldunet.fr. Available at: <https://www.journaldunet.fr/web-tech/dictionnaire-du-webmastering/1203583-imap-internet-message-access-protocol-definition-traduction/> [Accessed 30 May 2023].
* [] techniques, A. and SMTP, S., 2022. Serveur SMTP : définition et fonctionnement. [online] IONOS Digitalguide. Available at: <https://www.ionos.fr/digitalguide/email/aspects-techniques/serveur-smtp/> [Accessed 30 May 2023].
* [] Mailtrap. 2022. Postfix vs Sendmail vs Exim - Choosing MTA | Mailtrap. [online] Available at: <https://mailtrap.io/blog/postfix-sendmail-exim/> [Accessed 30 May 2023].
* [] StackShare. 2022. Why developers like Dovecot. [online] Available at: <https://stackshare.io/dovecot> [Accessed 30 May 2023].
* [] SMTPUTF8?, C., 2022. Configure Postfix and Dovecot-LMTP to receive mail via SMTPUTF8?. [online] Unix & Linux Stack Exchange. Available at: <https://unix.stackexchange.com/questions/320091/configure-postfix-and-dovecot-lmtp-to-receive-mail-via-smtputf8> [Accessed 30 May 2023].
* [] Postfix.org. 2022. Postfix SMTPUTF8 support. [online] Available at: <http://www.postfix.org/SMTPUTF8_README.html#:~:text=Enabling%20Postfix%20SMTPUTF8%20support,-There%20is%20more&text=The%20rest%20of%20your%20email,and%20down%2Dstream%20SMTP%20servers> [Accessed 30 May 2023].
* [] Why UW-IMAP? Why not Dovecot?. [online] Available at: <https://www.linuxquestions.org/questions/slackware-14/why-uw-imap-why-not-dovecot-791846/> [Accessed 30 May 2023].
* [] En.wikipedia.org. 2022. Comparison of mail servers - Wikipedia. [online] Available at: <https://en.wikipedia.org/wiki/Comparison_of_mail_servers> [Accessed 31 May 2023].
