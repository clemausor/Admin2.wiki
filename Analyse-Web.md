
# 1. Identification des fonctionnalités depuis le CdC 

-	Portail web publique 
-	Site de vente en ligne réservé aux revendeurs 
-	Site de gestion interne 
-	Base de données 
-	Viser une solution qui tend vers le développement durable 

# 2. Identification des besoins techniques

-	Site [www.woodytoys.be](http://www.woodytoys.be/) statique en HTML / CSS
-	Site b2b.woodytoys.be dynamique en PHP / MySql
-	ERP dynamique en PHP / MySql
-	Base de données 
-	Proxy ?

## Il faut donc : 

-	Choisir un hébergement de site web
-	Choisir un ERP
-	Un serveur pour l’intranet accessible seulement pour les employés
-	Un serveur pour le b2b accessible depuis l’extérieur
-	Base de données commune pour les requêtes externes et internes
-	Un serveur qui héberge la base de données
-	Un firewall qui protège l’accès à la base de données ainsi que l’accès au b2b (2 séparés ?)

# 3. Choix d'architecture

-	2 serveurs séparés : 1 pour l’intranet + ERP et 1 pour le b2b
-	Le serveur du b2b se trouvera en DMZ
-	Le serveur de l’intranet se trouvera en trusted zone 

# 4. Sélection du logiciel serveur web
	
Nous avons besoin de 2 serveurs web capable de répondre à des requêtes http.
Le logiciel devra être compatible avec un système Linux. 

## 4.3. Comparatif des logiciels serveurs web

### Apache: 
- Le logiciel est gratuit et Open Source
- mis à jour régulièrement et dispose de nombreux correctifs de sécurité
- flexible grâce à une multitude de modules pouvant y être intégré

- Pour les sites ayant un trafic Web très élevé, les performances peuvent être altérées
- L’ajout de trop d’options de configuration peut mener le serveur à des failles de sécurité

### Nginx: 
- Performant dans les connexions simultanées
- Met en cache les fichiers statiques pour les rendre disponibles dès qu’ils sont demandés.

- N’a pas la capacité de traiter du contenu dynamique (sans processus externe)

### Tomcat: 
- Open source 
- Flexible et stable
- Permet un bon niveau de sécurité

- Problème avec les installations SSL

### lighttpd: 

- très léger, n'utilise pas beaucoup de ram et CPU
- Open source
- Supporte tous les langages de programmation

- Manque de fonctionnalités avancées
- Pas beaucoup de documentation 
       
## 4.4. Choix du logiciel répondant au besoin client

Nous avons choisi de nous orienter vers la solution lighttpd. En effet, ce logiciel convient bien aux sites web dont l’entreprise à besoin et est aussi en accord avec le développement durable puisqu’il consomme peut de ram et CPU dont peu d’énergie.

# Bibliographie

https://blog.lws-hosting.com/serveur-dedie/quest-ce-que-apache-description-complete-dun-serveur-web-apache#Quels_sont_les_avantages_dApache
https://www.hostinger.fr/tutoriels/quest-ce-quapache-serveur-web-apache
https://www.kreativmedia.ch/fr/nginx-reverseproxy#:~:text=Nginx%20est%20beaucoup%20plus%20performant,de%20stockage%20par%20connexion%20client.
https://www.zdnet.fr/guide-achat/quels-sont-les-serveurs-web-open-source-39840852.htm
