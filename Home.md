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
        int responsecode = conn.getResponseCode();
        if(responsecode != 200) throw new RuntimeException("HttpResponseCode: " +responsecode);
        else {
            Scanner sc = new Scanner(url.openStream());
            String inline = "";
            while(sc.hasNext())
            {
                inline+=sc.nextLine();
            }
            System.out.println("\nJSON data in string format");
            System.out.println(inline);
            sc.close();
            JSONParser parse = new JSONParser();
            JSONArray jsonArray = (JSONArray) parse.parse(inline);
            List<String> idscours = new ArrayList<>();
            for(int i=0; i<jsonArray.size(); i++) {
                JSONObject jsonObject = (JSONObject) parse.parse(jsonArray.get(i).toString());
                idscours.add((String) jsonObject.get("idcours"));
            }
            return idscours;
        }
    }
* Apres vous pouvez faire les traitements sur la valeur renvoyée par cette fonction

### Ajout du microservice client
* Ajouter les dépendance précédentes en plus 
    * spring-cloud-starter-openfeign : pour le client feign permettant de se connecter aux autres microservices
    * spring-boot-starter-thymeleaf : pour la partie interface graphique
* Créer une interface proxy et adapter en fonction du code ci-dessous
    @FeignClient(name = "microservice-cours", url = "courscontainer:9090")
public interface MicroserviceCoursProxy {

    @GetMapping(value = "/cours")
    List<CoursBean> listeDesCours();

    @GetMapping( value = "/cours/{id}")
    CoursBean recupererUnCours(@PathVariable("id") int id);

    @PostMapping(value = "/addOrModifyCours", consumes = MediaType.APPLICATION_JSON_VALUE)
    public CoursBean ajouterModifierCours(@RequestBody CoursBean coursBean);

    @DeleteMapping(value = "deleteCours/{id}")
    public void supprimerCours(@PathVariable String id);

}


 
