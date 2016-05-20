#Intro:

##1) Tout d’abord nous avons créés 2 fichiers dans /Home :

    -Dimitri : Contiendra tous nos containers. 
    -Git hub : Contiendra tous les doubles des config pour notre compte  Git hub. 

###Lien pour mettre ses fichiers de config sur git hub : 

    -https://www.howtoforge.com/tutorial/install-git-and-github-on-ubuntu-14.04/

##2) Dans Dimitri nous allons crées le fichier Bind.

    -mkdir bind 

##3) Ce fichier contiendra un DockerFile : run.sh 
 
    - vim run.sh

##4) Dans ce DockerFile on va y mettre notre config pour la création de notre container. 

    -Mettre le fichier run.sh
    -Volume c’est pour les dossiers de partages avec github.
    -sameersbn/bind est l’image sur laquelle nous allons baser notre container.
    -p sont les ports d’accès au container.

##5) Maintenant on va lui donner des droits 

                    - cd ..
                    - chmod +x run.sh

##6) Il reste plus qu’a executer le script.

                   - ./run.sh

##7) Une fois le container créer, il faut configurer notre serveur DNS. Pour cela l’image choisie, prend en compte Webmin qui lui est une interface de configuration DNS.

    - Accès a votre serveur Dns : https://51.255.42.57:10000/
    - Login : par Defaut root.
    - Password : celui mit dans  le Dockerfile de bind.

###Les configurations pour notre réseau :

    - ns             	   IN      A       51.255.42.57  
    - mx            	   IN      A       51.255.42.57  
    - www                  IN      A       51.255.42.57  
    - b2b                  IN      A       51.255.42.57  
    - intranet             IN      A       51.255.42.57  

