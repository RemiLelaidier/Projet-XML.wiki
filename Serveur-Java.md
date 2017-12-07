## Pré-requis

- JDK 1.7 [à télécharger ici](http://www.oracle.com/technetwork/java/javase/downloads/java-archive-downloads-javase7-521261.html)
- Maven [Windows](https://maven.apache.org/guides/getting-started/windows-prerequisites.html), [Linux](https://doc.ubuntu-fr.org/maven)
- Un IDE qui gère JAVA [Eclipse](https://www.eclipse.org/downloads/) ou [IntelliJ](https://www.jetbrains.com/idea/download/)

## Initialisation

- Placer vous dans le dossier **serv**
- Créer le package web :
```terminal
$ mvn clean war:war
```
- Créer les sources depuis le XML
```
$ mvn jaxb2:xjc
```
- Lancer le serveur jetty :
```terminal
$ mvn jetty:run
```
- Le port par defaut est **8080**
- Pour accéder à l'api avec son navigateur, sur son navigateur on va à l'adresse :
```
127.0.0.1:8080/serv
```

## Routes de l'API

Tous les retours sont faits sous la forme d'un JSON

Methode      | Chemin        | Retour
------------ | ------------- | -------------
GET | **/centers/list** | La liste des centres de recherches de l'INRIA avec pour chaque centre :<ul><li>Nom du centre</li><li>La localisation du centre(longitude , latitude)</li><li>Nombre d'équipes actives dans le centre</li><li>Nombre d'équipes fermées dans le centre</li><li>Nombre de personnes par centre</li></ul>
GET | **/centers/{id}** | Les informations d'un centre désigné par son id : <ul><li>Nom du centre</li><li>Nombre de personnes dans le centre</li><li>Nombre d'équipes actives dans le centre</li><li>Nombre d'équipes fermées dans le centre</li></ul>
GET | **/teams/list/open** | La liste des équipes actives :<ul><li>Nom de l'équipe</li><li>Nombre de personnes dans l'équipe</li><li>Le nom du centre où elle se trouve</li></ul>
GET | **/teams/list/close** | La liste des équipes fermées :<ul><li>Nom de l'équipe</li><li>Nombre de personnes dans l'équipe</li><li>Le nom du centre où elle se trouve</li><li>La date de fermeture</li></ul>