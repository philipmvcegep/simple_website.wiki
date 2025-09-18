# Laboratoire 2 - Recommandations de séries 


## Mise en situation
En ce moment, nous avons un CRUD API, mais seulement une liste d'usagers... créons une app qui a du sens durant cette session!

Nous allons construire tranquillement une application de suggestion de séries. Chaque série a les paramètres suivants:  

- id
- titre 
- genre 
- nbEpisodes 
- note

Les utilisateurs pourront aussi noter les séries, les ajouter à une liste d'écoute, se faire recommander des choix en fonction de leurs intérêts et de leur liste d'écoute, de leur note, etc.

Nous allons commencer en douceur à monter le projet, en créant des séries et en créant des endpoints, des pages, des tests unitaires et des instructions sur le build Maven et l'intégration de nouveaux segments de code.

## Objectifs pédagogiques
1. Construire une application **Spring Boot** avec un **frontend simple** et un **backend REST**, permettant aux utilisateurs de gérer un catalogue de séries, garder un historique d’écoute et recevoir des recommandations.  
2. Gérer l’automatisation CI/CD avec **Maven, Jenkins**.
3. Créer des tests unitaires avec **JUnit**

---

## Stack
- **Backend :** Java + Spring Boot  
- **Frontend :** React.js  
- **Unit Tests :** JUnit  
- **CI/CD :** Maven + Jenkins
- **Getter-setter :** Lombok  

---

## Prérequis

### 1. Lombok
Lombok permet de générer automatiquement les getters, setters, constructeurs et autres méthodes utiles pour les entités.

#### Installation
1. Vérifier que `pom.xml` contient la dépendance :

```xml
   <dependency>
       <groupId>org.projectlombok</groupId>
       <artifactId>lombok</artifactId>
       <version>1.18.32</version>
       <scope>provided</scope>
   </dependency>
```
#### Installer l’extension Lombok dans VSCode

Ouvrir VS Code → Extensions (Ctrl+Shift+X)

Choisir Lombok Annotations Support for VS Code

#### Dans settings.json, ajouter:
 ```json
{
  "java.configuration.enableAnnotationProcessing": true
}
```

Voici comment utiliser Lombok pour générer les getter-setter automatiquement (@Data):

```java
import lombok.Data;

@Data
public class Series {
    private Long id;
    private String title;
    private String genre;
    private int nbEpisodes;
}
 ```

### 2. JUnit

Ajouter dans le pom.xml
```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-test</artifactId>
    <scope>test</scope>
</dependency>
```

Voici un test de base:

```java
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

class SeriesServiceTest {

    @Test
    void testEpisodesCount() {
        Series s = new Series();
        s.setNbEpisodes(24);
        assertEquals(24, s.getNbEpisodes());
    }
}
```

On peut l'exécuter avec 

```bash
mvn test
```

### 3. Jenkins
#### A. Installation
- Installation Linux:
```bash
sudo apt update && sudo apt install jenkins -y   # Ubuntu/Debian
```
- Installation Windows: 
Télécharger depuis : https://www.jenkins.io/download/ et installer comme service Windows.

#### B. Lancer Jenkins 
Utiliser la commande:
```bash
jenkins
```
le GUI de Jenkins est alors une interface web qui roule sur http://localhost:8080

#### C. Créer un pipeline
- Créer une nouvelle job de type **Pipeline** dans Jenkins. 
- Ajouter le Jenkinsfile suivant au repo Git:
```groovy
pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                sh 'mvn clean compile'
            }
        }
        stage('Test') {
            steps {
                sh 'mvn test'
            }
        }
        stage('Package') {
            steps {
                sh 'mvn package'
            }
        }
    }
}

```
**attention** changer sh pour bat en Windows.

## Features

### **Feature 0 - Base de données + ORM** 
- Ajouter les dépendances SQLite (le plus simple sur nos stations) et JPA à pom.xml:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>
<dependency>
    <groupId>org.xerial</groupId>
    <artifactId>sqlite-jdbc</artifactId>
    <version>3.45.1.0</version>
</dependency>
```

- Configurer la connexion dans application.properties
```properties
spring.datasource.url=jdbc:sqlite:series.db
spring.datasource.driver-class-name=org.sqlite.JDBC
spring.jpa.database-platform=org.hibernate.dialect.SQLiteDialect
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

- Ajouter les annotations JPA/Hibernate aux objets:
```java
import jakarta.persistence.*;
import lombok.Data;

@Data
@Entity
@Table(name = "series")
public class Series {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String title;
    private String genre;
    private int nbEpisodes;
    private double note;
}

```

- Créer les repositories

```java
import org.springframework.data.jpa.repository.JpaRepository;
import java.util.List;

public interface SeriesRepository extends JpaRepository<Series, Long> {
    List<Series> findByGenre(String genre);
}
```

Une fois que ce travail est fait, il ne reste que tout le reste, mais plus besoin d'utiliser du SQL directement pour faire les appels.

### **Feature 1 – CRUD des séries**
- Entité `Series` (id, titre, genre, nbEpisodes, note)
- Endpoints :  
  - `GET /series` → liste toutes les séries  
  - `GET /series/{id}` → détail d’une série  
  - `POST /series` → ajoute une série  
  - `PUT /series/{id}` → modifie une série  
  - `DELETE /series/{id}` → supprime une série  

---

### **Feature 2 – Recherche de séries**
- Endpoint : `GET /series/search?genre=...&minEpisodes=...`  
- Retourne les séries filtrées (Ex: GET /series/search?genre=Anime&minEpisodes=1000 retourne One Piece)
- Service `SeriesService.search()` avec critères simples
- Exemple pour findByGenre : 
#### A. Repository
```java
package com.tonprojet.repository;

import org.springframework.data.jpa.repository.JpaRepository;
import java.util.List;
import com.tonprojet.model.Series;

public interface SeriesRepository extends JpaRepository<Series, Long> {
    // Recherche par genre uniquement
    List<Series> findByGenre(String genre);
}
```

#### B. Service
```java
package com.tonprojet.service;

import org.springframework.stereotype.Service;
import java.util.List;
import com.tonprojet.model.Series;
import com.tonprojet.repository.SeriesRepository;

@Service
public class SeriesService {

    private final SeriesRepository seriesRepository;

    public SeriesService(SeriesRepository seriesRepository) {
        this.seriesRepository = seriesRepository;
    }

    /**
     * Recherche les séries par genre.
     * Si genre est null ou vide, retourne toutes les séries.
     */
    public List<Series> search(String genre) {
        if (genre == null || genre.isEmpty()) {
            return seriesRepository.findAll();
        } else {
            return seriesRepository.findByGenre(genre);
        }
    }
}
```
#### C. Controller
```java
package com.tonprojet.controller;

import org.springframework.web.bind.annotation.*;
import java.util.List;
import com.tonprojet.model.Series;
import com.tonprojet.service.SeriesService;

@RestController
@RequestMapping("/series")
public class SeriesController {

    private final SeriesService seriesService;

    public SeriesController(SeriesService seriesService) {
        this.seriesService = seriesService;
    }

    @GetMapping("/search")
    public List<Series> searchSeries(@RequestParam(required = false) String genre) {
        return seriesService.search(genre);
    }
}
```
- Ajouter findByNbEpisodesGreaterThanEqual et findByName

---

### **Feature 3 – Historique utilisateur**
- Étendre `User` avec champ `history` (`List<Series>`)  (JPA: @ManyToMany ou @JoinTable)
- Endpoints :  
  - `GET /users/{id}/history`  
  - `POST /users/{id}/history/{seriesId}` → ajoute une série vue  

---

### **Feature 4 – Recommandations**
- Endpoint : `GET /users/{id}/recommendations`  
- Logique simple :  
  - Identifier 2-3 genres les plus vus dans `history`  
  - Recommander 2-3 séries non encore vues pour chaque genre
- Service `RecommendationService`

---

### **Feature 5 – Tests unitaires**

#### test unitaires du service (dans src/test/java/com/tonprojet/service/SeriesServiceTest.java): 


TESTS :  
- CRUD des séries (addSeries, updateSeries, deleteSeries)

- Recherche par genre (search())

- Historique utilisateur (addToHistory)

#### test unitaires du controller (dans src/test/java/com/tonprojet/controller/SeriesControllerTest.java):
TESTS:
- Vérifier que les endpoints REST renvoient le bon status HTTP

- Vérifier que les données retournées correspondent à ce qu’on attend

---

### **Feature 6 – CI/CD Maven**
- `pom.xml` avec plugins build + test  
- Pipeline :  
  - `mvn clean compile`  
  - `mvn test`  
  - `mvn package`  
- Jenkinsfile 


### **Feature 7 - frontend**
- Ajouter une page qui filtre les séries en fonction des paramètres entrés.
- Ajouter une page pour consulter l'historique d'un utilisateur
- Améliorer le 'look' des pages
- Ajouter la navigation entre les pages


### **Feature 8 (bonus) – Amélioration de l'algo de recommandation **
Pistes d'exploration:
- Se baser sur des utilisateurs similaires
- Se baser sur des critères (ex: note, genre, titre) et donner un score
- Balancer les recherches récentes avec l'historique global 

---

##  Organisation Git
Chaque étudiant travaille sur une branche dédiée.
Suggestion de noms de branches:

- `feature/crud-series`  
- `feature/search-series`  
- `feature/user-history`  
- `feature/recommendations`  
- `feature/tests`  
- `feature/ci-cd`  
- `feature/frontend`  
- `feature/bonus`

Si vous trouvez une meilleure répartition des tâches, allez de l'avant! Vous êtes une équipe.

Bon courage

