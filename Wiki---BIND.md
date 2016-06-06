#Intro:

##1)Tout d’abord nous avons créés 2 fichiers dans /Home :

    -Dimitri : Contiendra tous nos containers. 
    -Github : Contiendra tous les doubles des config pour notre compte  Git hub. 

###Lien pour mettre ses fichiers de config sur git hub : 

    - https://www.howtoforge.com/tutorial/install-git-and-github-on-ubuntu-14.04/

##2) Dans Dimitri nous allons crées le fichier Bind.

    - mkdir bind 

##3) Creation du container :

    - Docker run -tid --name bind -p 53:53/udp -p 53:53/tcp -v /home/github/bind/:/etc/bind ubuntu:latest

##Instalation du service dans le container :
 
    - apt-get install bind9    
             
##On démarre et on rentre dans Bind :
    - docker start bind 
    - docker attach bind 

##Configuration du fichier etc/bind/named.conf.local

###Création du fichier :

     -  mkdir db.wt10.ephec-ti.be

   ### On entre dans le fichier :

      - vim db.wt10.ephec-ti.be
   
   ###La configuration :

zone "wt10.ephec-ti.be" IN {
           type master ;
           file "/etc/bind/db.wt10.ephec-ti.be";

};

##Configuration du fichier etc/bind/db.wt10.ephec-ti.be

- $TTL    604800

- @                       IN      SOA     ns.wt10.ephec-ti.be     admin.wt10.ephec-ti.be (
                       - 3       ;Serial
                       - 6048800 ;Refresh
                       - 86400   ;Retry
                       - 2419200 ;Expire
                       - 604800  ; Negative Cache TTL
         )
 ;

- @                       IN      NS              ns.wt10.ephec-ti.be.
- @                       IN      A               51.255.42.57


- ns                      IN      A       51.255.42.57
- b2b                     IN      A       51.255.40.54
- www                     IN      A       51.255.40.54
- intranet                IN      A       51.255.40.54
- mail                    IN      A       51.255.40.208
- wt10.ephec-ti.be.       IN      MX      10      mail
- Samba                   IN      A       51.255.40.57
- _sip._udp               SRV     0       5060    wt10.ephec-ti.be.
- _sip._tcp               SRV     0       5060    wt10.ephec-ti.be.