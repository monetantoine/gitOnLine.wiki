#Rapport Fail2ban:

##Introduction Fail2Ban :

Le rôle de fail2ban est de lire l’ensemble des tentatives de log des divers services (comme par exemple SSH, Apache ou encore FTP) pour récupérer les tentatives échouées, c’est à dire les erreurs d’authentification. Ainsi après un nombre de connexion prédéfinit (maxretry) qui échoue, Fail2ban va bannir l’adresse IP de la source qui tente la connexion. Cela a pour but de rajouter une couche de protection pour éviter le forçage brut du système. Fail2Ban sera donc installer dans notre cas sur chaque container qui pourrait être forcé. 

###Fail2ban chez nous sera mis à chaque service nécessitant une protection.

##1) Installation et le lancer :

      - apt-get install fail2ban 
      - fail2ban-client –x start

##2) L’erreur est humaine donc il y a des adresses qui même si elles se trompent ne doivent pas être bannis :

      - Edit le fichier :  /etc/fail2ban/jail/.conf
 
      --> ignoreip = 127.0.0.1 LIpANePasTenirCompte

##3) Maintenant les services à surveiller :

    - Edit le fichier : /etc/fail2ban/jail/.conf
           --> enabled = true     //l’activation
           --> port =ssh,sfdp      //les ports à bloquer
           --> filter =sshd            // type de filtre
           --> logpath= /var/log/auth.log   //fichier de log à lire
           --> maxretry=  6    // nombre de tentatives
 
##4) On restart le systeme :

      - fail2ban-client reload

##5) On verifie nos prisons :

      - fail2ban-client status 
