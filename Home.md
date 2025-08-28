# Laboratoire 1 – Spring Boot + Git Flow

Bienvenue dans le premier laboratoire de la session !  
L’objectif est de prendre en main **Spring Boot**, pratiquer **Git Flow** et préparer le projet pour les prochaines étapes.

---

## Objectifs pédagogiques

1. Comprendre et appliquer **Git Flow**.  
2. Créer et utiliser des branches `feature/*`, `develop` et `main`.  
3. Développer un backend Spring Boot minimal avec **endpoints CRUD**.  
4. Connecter le frontend React existant au backend.  
5. Pratiquer le travail en équipe et le versionnement collaboratif.  

---

##  Prérequis

- Java + Spring Boot installé 
- Accès à deux repos **privés** pour votre équipe: frontend et backend.  
- Projet frontend React minimal: https://github.com/philipmvcegep/simple_website

---

## 1. Organisation des repos

Chaque équipe doit **travailler dans ses propres repos privés** 
- Le repo original contient le squelette minimal du projet.  
- Philip sera ajouté comme collaborateur sur les deux repos pour suivre les PRs.

---

## 2. Git Flow simplifié

### Branches principales

| Branche | Usage |
|---------|------|
| `main`  | Code stable et validé |
| `develop` | Intégration des nouvelles fonctionnalités |

### Branches secondaires

| Branche | Usage |
|---------|------|
| `feature/<nom>` | Développement d’une fonctionnalité spécifique |
| `bug/<nom>` | Sert à appliquer un correctif pour un bug spécifique) |

---

## 3. Workflow Git

1. Cloner votre repo privé.  
2. Créer la branche `develop` depuis `main`.  
3. Pour chaque tâche, créer une branche `feature/<nom-tache>` à partir de `develop`.  
4. Développer la fonctionnalité, puis commit et push régulièrement.  
5. Ouvrir une Pull Request (PR) vers `develop` pour validation par un coéquipier.  
6. Supprimer la branche `feature` après merge.  
7. Quand toutes les features sont testées, ouvrir une PR de `develop` vers `main`.

---

## 4. Découpage des features

Chaque feature correspond à une branche `feature/<nom>`.

---

### Feature 1 : Initialisation projet Spring Boot
- Créer un projet Spring Boot minimal avec **Spring Web** et Maven: https://start.spring.io/ 
- Ajouter la structure `Application.java`.  
- Ajouter dépendances nécessaires pour le futur CRUD et la connexion frontend.  
- Branche : `feature/init-springboot`  

---

### Feature 2 : Endpoint `/persons` en mémoire
- Créer l’entité `Person` (id, name, age, gender).  
- Créer `PersonService` qui contient une **liste de personnes en mémoire ou depuis CSV**.  
- Créer `PersonController` avec `/persons` qui retourne toutes les personnes en JSON.  
- Branche : `feature/persons-endpoint`  
- Objectif : vérifier que Spring Boot tourne et que React peut fetcher `/persons`.

---

### Feature 3 : Endpoint `/persons/search`
- Ajouter `/persons/search?name=<texte>` pour filtrer les personnes par nom.  
- La searchbar React doit maintenant **fetcher `/persons/search`** pour obtenir les résultats filtrés.  
- Branche : `feature/persons-search-endpoint`  

---

### Feature 4 : CRUD minimal pour `/persons`
- Ajouter les endpoints :  
  - `POST /persons` → ajouter une personne  
  - `PUT /persons/{id}` → mettre à jour une personne  
  - `DELETE /persons/{id}` → supprimer une personne  
- Les données peuvent rester en mémoire pour l’instant.  
- Branche : `feature/persons-crud-endpoints`  

---

### Feature 5 : Transfert de la base de données au backend
- Remplacer la liste en mémoire par la lecture depuis le **CSV existant** ou un fichier simple.  
- Adapter `PersonService` pour retourner les données réelles.  
- Vérifier que `/persons` et `/persons/search` retournent les bonnes données.  
- Branche : `feature/load-csv-backend`  

---

### Feature 6 : Connexion frontend → backend
- Adapter le frontend React pour utiliser les endpoints `/persons` et `/persons/search`.  
- Vérifier que la **searchbar fonctionne via API**.  
- Branche : `feature/frontend-integration`  

---

### Feature 7 (optionnelle) : Améliorations frontend
- Modifier quelques aspects visuels : couleurs, polices, affichage de la liste.  
- Ajouter des indicateurs de chargement ou messages d’erreur côté UI.  
- Branche : `feature/ui-tweaks`  
- **Effort récompensé** : créativité et améliorations visuelles seront valorisées.

---

## 5. Conseils pour le travail

- Créez une **branche feature par fonctionnalité**.  
- Commits fréquents et descriptifs.  
- Testez vos endpoints avec **Postman** avant d’intégrer le frontend.  
- Ouvrir des PRs vers `develop` pour validation.  
- Supprimer les branches feature après merge pour garder le repo propre.  
- Une fois toutes les features testées, PR finale de `develop` vers `main`.

---

## 6. Bonnes pratiques

- Commits fréquents et clairs.  
- Toujours travailler dans **feature/** ou **develop**, jamais dans `main`.  
- Respecter Git Flow et workflow PR.  

---

## 7. Schéma simplifié du Git Flow
```
main ──────────────●─────────────  
        \  
         develop ──●──●──●────────  
                     \  
                  feature1  
                  feature2  

```
---

## 8. Validation du labo

- `main` contient les endpoints CRUD et la searchbar fonctionnelle.  
- Backend fonctionne avec Spring Boot et retourne JSON correct.  
- Frontend React connecté et filtre correctement les personnes.  
- Workflow Git Flow respecté, PRs ouvertes et validées.

---

Bonne chance et amusez-vous bien ! 
