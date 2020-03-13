# Wiki du projet mise en place d'une architecture à base de microservices
------------------------------------------------------------------------------------------------------------------
### Ajout d'un microservice par exemple pour la gestion des cours
* Rendez vous sur spring initializr sélectionner les dépendances : 
    * spring-boot-starter-web : pour spécifier que c'est une application web
    * spring-boot-starter-data-jpa : pour utiliser jpa pour la persistence
    * derby : pour la base de données embarquée
    * springfox-swagger-ui : pour la documentation swagger
    * spring-cloud-starter-netflix-eureka-client : pour pouvoir enregistrer le client sur le serveur eureka

Ajouter le plugin docker pour pouvoir générer l'image docker ci-dessous : 
<plugin>
        <groupId>com.spotify</groupId>
             <artifactId>dockerfile-maven-plugin</artifactId>
             <version>1.4.3</version>
             <executions>
                 <execution>
                     <id>cours</id>
                     <goals>
                         <goal>build</goal>
                     </goals>
                 </execution>
             </executions>
             <configuration>
             <repository>docker.io/docker-cours</repository>
                 <tag>${project.version}</tag>
             </configuration>
         </plugin>
    
