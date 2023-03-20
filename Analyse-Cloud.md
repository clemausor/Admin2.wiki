# Admin II : Analyse du choix d’une infrastructure Cloud

## 1. Identification des besoins fonctionnels pour l'hébergement des containers

- hébergement de l’infrastructure dans le cloud 
- migration facilitée en cas de changement de fournisseur 
- sécurité de l’infrastructure 
- réalisation en phase avec le développement durable 


## 2. Identification des besoins techniques découlant de l'étape précédente

Afin de répondre aux besoins fonctionnels, les éléments techniques suivants devront être mis en place :

- L’infrastructure sera hébergée dans le cloud grâce à un hébergeur de conteneurs
- La configuration d'un pare-feu sera nécéssaire pour protéger le réseau interne
- Un VPN sera mis en place pour sécuriser l'accès au réseau interne hébergé à distance

En résumé il faudra donc choisir le meilleur hébergeur cloud répondant aux besoins de l’entreprise en prenant en compte la sécurité, la fiabilité, la disponibilité et le coût. 



## 3. Identification des choix architecturaux à poser 

L'hébergeur doit être capable d'héberger notre infrastructure mais pas seulement. 
- Il doit être en mesure de nous permettre de configurer un pare-feu pour protéger l'accès au réseau interne ainsi qu'à la DB 
- Il doit également pouvoir nous fournir un VPN étant donné que les services internes seront hébergés à distance, les employés doivent pouvoir y accéder et communiquer avec, sans qu'aucune information de cette partie du réseau ne soit accessible par un tiers utilisateur et sans qu'aucune trace ne soit laissée sur le passage. 





## 4. Choix des solutions d’hébergement 

### 4.1 Identification des critères de sélection

Différents critères vont pouvoir nous aider dans la sélection de notre hébergeur cloud. 
En toute logique, l’hébergeur doit prendre en charge les conteneurs Docker étant donné qu’on utilise ce format pour l’infrastructure. 
Ensuite, en cas de changement de fournisseur, la migration doit pouvoir se faire aisément. 
Les performances ne sont pas la priorité pour cette entreprise. 
Cependant, la sécurité joue un rôle majeur dans le choix de l’hébergeur car les services internes seront hébergés à distances. 
L’entreprise a instauré le développement durable comme valeur forte, cela doit donc être pris en compte dans le choix. La plateforme choisie sera une plateforme qui utilise une énergie renouvelable, surveille sa consommation et son empreinte carbone. 














### 4.2 Identification des candidats

Il existe pas mal d’hébergeur cloud sur le marché dont les plus remarquables sont :

Amazon Web Services (AWS) : Leader sur le marché, la plateforme la plus complète et la plus adoptée dans le monde. AWS propose plus de 200 services, personnalisables en fonction des besoins. AWS sera très adapté aux gros projets. [2] Propose 2 services d’hébergement de conteneurs, dont Amazon Elastic Container Service, le service Fargate permet de déployer des conteneurs en quelques clics seulement.  AWS présente plusieurs plans pour la tarification : payer seulement pour ce qu’on utilise ou payer à l’avance en fonction de l’estimation des besoins.  [4] Ils visent à être alimenté totalement via énergie renouvelable d’ici 2030, ils ont déjà dépassé les 50% depuis 2018. 

Azure : En deuxième position sur le marché dans le monde. Azure est la plateforme applicative en cloud de Microsoft. Les services proposés par Azure sont fort comparables à ceux d’AWS. Se revendique comme un peu moins couteuse mais le plan est semblable, on paye pour les services nécessaires. [2] Azure Container Service est son service d’hébergement de conteneurs. Le service est gratuit, le client ne paye que pour les machines virtuelles, le stockage et les resources réseau. [4] Azure sera alimenté entièrement par des énergies renouvelables d’ici 2025.  Ils compensent également toutes leurs émissions carbones depuis 2012 et se sont fixés l’objectif de devenir une entreprise à impact carbone négatif d’ici 2030. 

Heroku : Heroku est hébergé sur AWS mais contrairement à lui, il y a beaucoup moins de choses à configurer, tout est immédiatement disponible. Heroku est une bonne solution moins chère et simple d’utilisation pour des petites entreprises. Il n’est pas recommandé pour des applications plus lourdes. [2]

DigitalOcean : Plateforme en compétition avec AWS. Très simple à prendre en main, fonctionnant uniquement sur Linux et bon marché. [2] Ils utilisent des énergies renouvelables à 100% pour alimenter ses centres de données, ont mis en place un programme de compensation carbone liées à leurs activités, fournissent des conseils à leurs clients pour optimiser leur utilisation de la plateforme. 

Google Cloud : Plateforme de Google, moins chère que ses concurrents. [2] Les centres de données sont entièrement alimentés par des sources renouvelables depuis 2021 et ont atteint l’objectif de compensation carbone de leurs activités depuis 2017.

StackPath : Plateforme qui permet de traiter les conteneurs très rapidement. La facturation se fait en fonction du nombre de conteneurs en cours d’exécution. [3]

Kamatera : Plateforme se revendiquant comme une des plus rapide et à un tarif avantageux. Permet d’ajouter des réseaux privés et pare-feux, fonctionne avec Windows et Linux. [3]


## 5. Synthèse de la solution finale et de son architecture 

Après analyses, notre choix final d’hébergeur cloud se tournera vers DigitalOcean. Le service correspond aux critères attendus et suffit amplement à cette petite entreprise. Digital Ocean est est un modèle de cloud computing IaaS, ce qui permet d’avoir plus de liberté sur la configuration de l’infrastructure. De plus, DigitalOcean propose un VPN, qui nous sera bien utile. Cet hébergeur agit en phase avec le développement durable en utilisant des sources d'énergies renouvelables et en compensant son empreinte carbone. Quant à la tarification, nous pouvons largement nous contenter du plan à 5€ par mois.








## Bibliographie


Utilisation de ChatGPT dans le but de mieux comprendre l’hébergement cloud ainsi que les différentes solutions envisageables, leurs avantages et inconvénients ainsi que pour avoir son avis sur le fait d’héberger les services internes à distance.


[1] Edward Jones, https://kinsta.com/fr/blog/aws-vs-azure/ , 11 janvier 2023, consulté le 6/3/2023.

[2] Sofiya Merenych, https://clockwise.software/blog/amazon-web-services-introduction-largest-cloud-services-provider/ , 29 avril 2022, consulté le 7/3/2023. 

[3] Avi, https://geekflare.com/fr/docker-hosting-platforms/ , 15 février 2023, consulté le 7/3/2023.

[4] Tom Nolle, https://www.lemagit.fr/conseil/Gestion-de-containers-quelle-solution-choisir-1 , 2 mai 2018, consulté le 7/3/2023.