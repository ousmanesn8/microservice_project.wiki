# Wiki du projet mise en place d'une architecture à base de microservices
------------------------------------------------------------------------------------------------------------------
### Ajout d'un microservice par exemple pour la gestion des cours
* Rendez vous sur spring initializr sélectionner les dépendances : 
    * spring-boot-starter-web : pour spécifier que c'est une application web
    * spring-boot-starter-data-jpa : pour utiliser jpa pour la persistence
    * derby : pour la base de données embarquée
    * spring-cloud-starter-netflix-eureka-client : pour pouvoir enregistrer le client sur le serveur eureka

* Ajouter le plugin dockerfile-maven-plugin pour générer l'image docker durant le package
* Implémentez les fonctionnaliter dans votre controller
* Ajouter l'annotation @EnableDiscoveryClient sur la classe où se trouve votre programme principal pour lui permettre de s'enregistrer sur le serveur eureka
* Mettre la définition des tables dans le repertoire resources et l'appeler schema-mysql.sql
* Dans le fichier properties ajouter : 
    * Pour configurer la base de donnée les instructions suivantes : 
        * spring.jpa.show-sql=true
        * spring.jpa.hibernate.ddl-auto=create
        * spring.datasource.url=jdbc:derby:mydb;create=true
        * spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.DerbyTenSevenDialect
    * Pour permettre aux autres microservices d'appeler ce microservice par son nom spécifier      
        * spring.application.name=microservice-cours
    * Mettre le port sur le quel sera accessible le microservice
        * server.port = 9090
    * Mettre cette instruction pour permettre d'enregistrer le microservice sur le serveur eureka
        * eureka.client.serviceUrl.defaultZone=http://eurekacontainer:8761/eureka/
        * Ne pas oublier que eurekacontainer est le nom du conteneur sur le quel tourne votre serveur eureka

### Ajout du microservice qui permet de faire l'affectation d'un cours à un enseignant
* Ajouter les dépendances précedentes

 
