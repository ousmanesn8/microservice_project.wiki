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
* Pour permettre le chargement des données provenant du microservice cours voici le code : 

public List<String> loadCours() throws IOException, ParseException {
        URL url = new URL("http://courscontainer:9090/cours");
        HttpURLConnection conn = (HttpURLConnection)url.openConnection();
        conn.setRequestMethod("GET");
        conn.connect();
        ...
    }
* Apres vous pouvez faire les traitements sur la valeur renvoyée par cette fonction

### Ajout du microservice client

* Ajouter les dépendance précédentes en plus 
    * spring-cloud-starter-openfeign : pour le client feign permettant de se connecter aux autres microservices
    * spring-boot-starter-thymeleaf : pour la partie interface graphique
* Créer une interface proxy et adapter en fonction du code ci-dessous : 

    @FeignClient(name = "microservice-cours", url = "courscontainer:9090")
public interface MicroserviceCoursProxy {

    @GetMapping(value = "/cours")
    List<CoursBean> listeDesCours();

    ...

}

* Ajouter les pages web dans le repertoire template

### Le serveur eureka

* Ajouter la dépendance : 
    * spring-cloud-starter-netflix-eureka-server : pour dire que c'est un serveur eureka

### La partie docker

* Rendez vous dans les fichiers Dockerfile pour voir à quoi ça ressemble
* Rendez vous dans le fichier docker-compose.yml pour voir à quoi ça ressemble
* noté que tous les microservices et le serveur doivent appartenir au même réseau spécifié dans le docker compose

### Maven multimodule

* Dans chaque microservice ajouter : 

   - `<`parent`>`
       -  `<`artifactId>microservice_project`</`artifactId`>`
       -  `<`groupId>ms.multiModule`</`groupId`>`
       -  `<`version>0.0.1-SNAPSHOT`</`version`>`
    - `</`parent`>`

* Dans le dossier microservice_project créer un pom xml et ajouter 
> 
- `<`modules`>`
        -  `<`module`>`cours`</`module`>`
	-  `<`module`>`enseignant`</`module`>`
	-  `<`module`>`client-cours-enseignant`</`module`>`
	-  `<`module`>`cours-enseignant`</`module`>`
	-  `<`module`>`discovery`</`module`>`
- `</`modules`>`
> 
- `<`parent`>`
    -  `<`groupId`>`org.springframework.boot`</`groupId`>`
    -  `<`artifactId`>`spring-boot-starter-parent`</`artifactId`>`
    -  `<`version`>`2.2.2.RELEASE`</`version`>`
    -  `<`relativePath`/>`
-  `</`parent`>`