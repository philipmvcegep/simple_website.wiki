# Epic : Gestion et découverte de séries avec ratings et tendances

**Description :**  
Permettre aux utilisateurs de consulter des séries, d’évaluer des épisodes et des séries, de découvrir les contenus populaires via un onglet “Tendances”, tout en sécurisant l’accès avec une authentification JWT. Avant l’authentification, permettre aux développeurs de simuler des données réalistes pour tester l’application.

---

## Fonctionnalités incluses
- **Simulation de données** : Générer séries, épisodes, utilisateurs, ratings, historiques.  
- **JWT Authentication** : Connexion, validation des tokens, sécurité des mots de passe.  
- **Trending Tab** : Affichage des séries populaires, basé sur vues/rating récents.  
- **Ratings (Episodes + Series)** : Évaluer épisodes et séries, voir les notes moyennes, modifier ses évaluations.  

---

## Fonctionnalité 1 : Données simulées

### Récit utilisateur 1.1
**En tant que** développeur/testeur,  
**Je veux** générer des données simulées pour les séries, épisodes, évaluations et historiques d’utilisateurs  
**Afin de** pouvoir tester l’application avant de mettre en place l’authentification.

- ✅ **Critères d’acceptation :**
  - Le système peut remplir automatiquement la base de données avec :  
    - Une liste de séries et leurs épisodes  
    - Des utilisateurs fictifs  
    - Des évaluations par utilisateur (ratings par épisode et par série)  
    - Des historiques de visionnage par utilisateur  
  - Les données sont réalistes (ex : notes entre 1 et 5, vues aléatoires, dates de visionnage plausibles) et cohérentes (pas de ratings pour des séries inexistantes).

### Récit utilisateur 1.2
**En tant que** développeur/testeur,  
**Je veux** que les données simulées incluent des variations d’activité pour les utilisateurs  
**Afin de** pouvoir tester la logique “Trending”.

- ✅ **Critère d’acceptation :**  
  Certaines séries ont plus de vues ou de notes dans les 7 derniers jours pour simuler la tendance “hot”.

---

## Fonctionnalité 2 : Login JWT

### Récit utilisateur 2.1
**En tant que** utilisateur,  
**Je veux** me connecter avec mon courriel et mon mot de passe  
**Afin d’**accéder aux fonctionnalités protégées (comme les évaluations).

- ✅ **Critère d’acceptation :** Quand j’envoie un POST à `/auth/login` avec des identifiants valides, je reçois un jeton JWT.  
- ❌ **Refus :** Si le mot de passe est incorrect → renvoie 401 Unauthorized.

### Récit utilisateur 2.2
**En tant que** utilisateur,  
**Je veux** que mon jeton JWT soit validé automatiquement à chaque requête  
**Afin de** rester connecté sans retaper mon mot de passe.

- ✅ **Critère d’acceptation :** Les requêtes avec `Authorization: Bearer <token>` accèdent à l’endpoint protégé.  
- ❌ **Refus :** Sans jeton → 403 Forbidden. Jeton expiré → 401 Unauthorized.

### Récit utilisateur 2.3
**En tant que** utilisateur,  
**Je veux** que mon mot de passe soit stocké de manière sécurisée  
**Afin de** protéger mes données.

- ✅ **Critère d’acceptation :** Les mots de passe sont hachés avec BCrypt.

---

## Fonctionnalité 3 : Onglet tendances

### Récit utilisateur 3.1
**En tant que** utilisateur,  
**Je veux** voir un onglet “Tendances”  
**Afin de** trouver rapidement ce qui est populaire.

- ✅ **Critère d’acceptation :** Lorsque j’appelle `/series/trending`, je reçois la liste des 10 séries les plus populaires.

### Récit utilisateur 3.2
**En tant que** utilisateur,  
**Je veux** que les évaluations influencent les tendances  
**Afin que** les séries de qualité apparaissent en tête.

- ✅ **Critère d’acceptation :** Le score d’une série est calculé ainsi :  

```java
score = vues × facteur1 + note moyenne × facteur2
```

---

## Fonctionnalité 4 : Évaluations (Episodes + Séries)

### Récit utilisateur 4.1
**En tant que** utilisateur connecté,  
**Je veux** évaluer un épisode spécifique  
**Afin de** partager mon opinion.

- ✅ **Critère d’acceptation :** POST `/ratings/episode/{id}` enregistre l’évaluation associée à mon compte utilisateur.

### Récit utilisateur 4.2
**En tant que** utilisateur connecté,  
**Je veux** évaluer une série entière  
**Afin de** donner un retour global.

- ✅ **Critère d’acceptation :** POST `/ratings/series/{id}` enregistre mon évaluation au niveau de la série.

### Récit utilisateur 4.3
**En tant que** utilisateur,  
**Je veux** voir la note moyenne d’une série et de ses épisodes  
**Afin de** décider quoi regarder.

- ✅ **Critère d’acceptation :** GET `/ratings/series/{id}` et GET `/ratings/episode/{id}` renvoient la note moyenne.

### Récit utilisateur 4.4
**En tant que** utilisateur,  
**Je veux** pouvoir mettre à jour mon évaluation si je change d’avis  
**Afin de** que mon opinion reste à jour.

- ✅ **Critère d’acceptation :** La réévaluation de la même série/épisode met à jour l’entrée existante au lieu de créer un doublon.
