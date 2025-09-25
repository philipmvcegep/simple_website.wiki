# EPIC 4 – CI/CD Maven / Docker / Jenkins 

## Fonctionnalité 1 : Connexion et setup de l’environnement

### Tâche 1.1 : Accès SSH au serveur
- 📝 Configurer et vérifier l’accès SSH et vérifier que Docker Engine est bien installé.
- ✅ Critères d’acceptation :
  - Connexion SSH fonctionnelle depuis le poste autorisé.
  - Possibilité de créer un container bidon, de le voir et de le supprimer.

### Tâche 1.2 : Préparer l’image Docker standard
- 📝 Créer un Dockerfile pour installer Maven, JDK et Jenkins.
- ✅ Critères d’acceptation :
  - Image Ubuntu construite avec Maven, JDK et Jenkins.
  - Test de build et lancement de container réussi.

### Tâche 1.3 : Automatisation Makefile
- 📝 Écrire un Makefile pour automatiser les commandes Docker : build, run, exec.
- ✅ Critères d’acceptation :
  - `make build` construit l’image Docker.
  - `make run` démarre un container fonctionnel.
  - `make exec` ouvre un shell dans le container.
  - `make stop` stoppe et supprime le container.
  - `make test` roule les tests unitaires
  - `make restart` fait stop, build et run pour réinitialiser le container.

### Tâche 1.4 : Vérification de l’environnement Maven
- 📝 Exécuter `mvn clean test` (ou `make test`) dans le container pour valider le setup.
- ✅ Critères d’acceptation :
  - Build Maven complet sans erreur.
  - Tests unitaires réussis.

---

## Fonctionnalité 2 : Documentation complète

### Tâche 2.1 : JavaDocs
- 📝 Générer automatiquement la documentation JavaDoc pour le projet Maven.
- ✅ Critères d’acceptation :
  - Toutes les fonctions sont commentées.
  - Documentation créée dans `/target/site/apidocs`.
  - Accessible depuis le container ou serveur.

### Tâche 2.2 : README.md
- 📝 Rédiger un README.md avec instructions d’installation et d’utilisation.
- ✅ Critères d’acceptation :
  - Instructions Docker, Maven et Jenkins complètes.
  - Liens vers la documentation JavaDoc et la documentation du stack inclus.

### Tâche 2.3 : Documentation du stack
- 📝 Documenter les versions et configurations du stack technique.
- ✅ Critères d’acceptation :
  - Versions JDK, Maven, Docker, Jenkins précisées.
  - Backend, frontend, base de données utilisées.
  - Commandes Makefile.
  - Bonnes pratiques d’usage incluses (Gestion des containers, utilisation du Makefile, convention des noms des images et containers, etc.).

---

## Fonctionnalité 3 : Pipeline Jenkins avancé

> Jenkins tourne dans son propre container, le pipeline manipule les containers projet.

### Tâche 3.1 : Stage Build & Package
- 📝 Jenkins compile et package le projet Maven.
- ✅ Critères d’acceptation :
  - `mvn clean package` produit les artifacts `.jar` ou `.war`.
  - Logs et reports de tests visibles dans Jenkins.

### Tâche 3.2 : Stage Docker Build
- 📝 Construire une image Docker pour le projet Maven.
- ✅ Critères d’acceptation :
  - Image Docker taggée correctement (`monapp:${BUILD_NUMBER}`).
  - Container testable localement.

### Tâche 3.3 : Stage Test
- 📝 Lancer les tests unitaires et integration tests dans Jenkins.
- ✅ Critères d’acceptation :
  - Résultats de tests visibles dans Jenkins.
  - Rapports de couverture (JaCoCo) générés.

### Tâche 3.4 : Stage Succès / Notification
- 📝 Envoyer une notification en cas de pipeline réussi.
- ✅ Critères d’acceptation :
  - Notification Teams, Discord ou email envoyée.
  - Logs et artefacts accessibles pour l’équipe.

---
## Fonctionnalité 4 : Couverture de code avec JaCoCo

### Tâche 4.1 : Intégration JaCoCo
- 📝 Configurer le projet Maven pour générer des rapports de couverture avec JaCoCo.
- ✅ Critères d’acceptation :
  - Plugin JaCoCo ajouté dans le `pom.xml`.
  - Rapports générés automatiquement à chaque build.

### Tâche 4.2 : Vérification de la couverture
- 📝 Définir un seuil minimal de couverture.
- ✅ Critères d’acceptation :
  - Couverture de test minimale : 75%.
  - Rapports consultables dans `target/site/jacoco/index.html` ou via Jenkins.

### Tâche 4.3 : Intégration dans le pipeline Jenkins
- 📝 Jenkins collecte et publie les rapports JaCoCo.
- ✅ Critères d’acceptation :
  - Les résultats de couverture sont visibles dans Jenkins.
  - Alertes ou échec de build si la couverture minimale n’est pas atteinte.
