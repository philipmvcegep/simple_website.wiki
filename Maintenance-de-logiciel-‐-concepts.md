# Gestion de projet et maintenance logicielle


## 1  Types de maintenance logicielle
1. Corrective : Corriger les bugs ou défauts.
2. Préventive : Éviter que des problèmes n’apparaissent (ex : mise à jour, refactoring).
3. Évolutive : Ajouter de nouvelles fonctionnalités.
4. Adaptative : Adapter le logiciel à un nouvel environnement ou une nouvelle plateforme.

## 2  Importance de la maintenance
- Permet au logiciel de rester fonctionnel et sûr.
- Améliore la performance et l’expérience utilisateur.
- Évite des coûts plus élevés si on laisse les bugs s’accumuler.
- Permet une adaptation aux nouvelles exigences ou technologies.

## 3  Phases typiques de la maintenance
1. Analyse → Identifier les problèmes ou besoins.
2. Planification → Décider des corrections ou améliorations.
3. Implémentation → Modifier le code, ajouter des fonctionnalités.
4. Tests → Vérifier que les modifications fonctionnent et n’introduisent pas de nouveaux bugs.
5. Déploiement → Mise en production ou mise à jour.
6. Suivi → Monitorer et documenter les changements pour l’avenir.

## 4  Rôles essentiels
- Project Owner / Product Owner → Définit la vision, priorise les fonctionnalités.
- Project Manager → Coordonne les ressources, suit le planning, s’assure du respect des délais.
- Équipe technique → Développe, teste, déploie et maintient le logiciel.

## 5  Méthodes de gestion de projet

### Waterfall (Cycle en V / Cascade)
- Description : Processus séquentiel avec étapes fixes : analyse → conception → développement → tests → déploiement → maintenance.
- Avantages : Clair, facile à planifier, bon pour projets stables.
- Inconvénients : Peu flexible, difficile de corriger après le début, peu adapté aux changements fréquents.

### Agile
- Description : Processus itératif et incrémental. Petites versions livrées régulièrement.
- Méthodes courantes : Scrum, Kanban, Lean, XP
- Avantages : Flexible, rapide, encourage la collaboration, feedback régulier.
- Inconvénients : Peut être flou sans discipline, nécessite engagement constant de l’équipe.

### Scrum
- Rôles clés :
  - Product Owner : décide des priorités et définit les exigences.
  - Scrum Master : facilite le processus et élimine les obstacles.
  - Équipe de développement : implémente les fonctionnalités.
- Artefacts :
  - Epic : gros bloc de travail (ex : “Gestion des séries avec ratings et tendances”).
  - User Story : petite fonctionnalité décrite du point de vue de l’utilisateur.
  - Backlog : liste priorisée des stories à réaliser.
  - Sprint : cycle de travail court (1–4 semaines).

### Kanban
- Description : Méthode visuelle de gestion des tâches, flux continu.
- Tableau Kanban : colonnes typiques → “À faire”, “En cours”, “Terminé”.
- Avantages : Flexible, simple à suivre, identifie rapidement les goulots d’étranglement.

## 6  User Stories (Récits utilisateur)
- Format classique :
  > En tant que [rôle], je veux [fonctionnalité] afin de [bénéfice].
- Exemple :
  > En tant qu’utilisateur, je veux évaluer un épisode afin de partager mon opinion.
- Bonnes pratiques :
  - Petite et spécifique
  - Testable / vérifiable
  - Priorisée dans le backlog


## 7  Lean 

### Livraison de valeur continue
- Prioriser les fonctionnalités qui apportent le plus de valeur au client.
- Réduire le temps entre l’idée et la livraison.

### Élimination des gaspillages (Waste)
- Supprimer étapes inutiles, réunions trop longues, code non utilisé, fonctionnalités superflues.

### Apprentissage continu et adaptation
- Feedback rapide → ajuster produit et processus.
- Itérations courtes pour tester et apprendre.

### Décision au bon endroit
- Décentraliser les décisions → les équipes connaissent mieux le produit.
- Favorise autonomie et réactivité.

### Qualité intégrée
- Tester en continu, automatiser tests et CI/CD.
- La qualité est intégrée dans le processus, pas ajoutée à la fin.

### Optimiser le flux de travail
- Visualiser les tâches, limiter le travail en cours (WIP), réduire goulots d’étranglement.
- Méthodes : Kanban, tableaux de flux, métriques de cycle time.

### Système de mesure et transparence
- Mesurer la valeur livrée, performance des équipes, temps de cycle.
- Outils : burndown chart, cumulative flow diagram, lead time, throughput.

### Pratiques clés

- **Backlog priorisé** → travailler sur les items les plus importants.
- **Sprints / itérations courtes** → adaptation rapide aux changements.
- **Kanban** → gestion du flux de travail en continu.
- **Daily Standup** → synchronisation rapide et identification des blocages.
- **Retrospectives** → amélioration continue du processus et de l’équipe.
- **Definition of Done** → critères clairs pour considérer une tâche terminée.
- **DevOps et CI/CD** → livrer rapidement et fiablement avec qualité intégrée.

### Essence de Lean-Agile
- Créer de la valeur rapidement.
- Réduire les gaspillages.
- Apprendre et s’adapter constamment.
- Intégrer la qualité dans le processus.


## 9  Extreme Programming (XP)

### Communication
- Collaboration étroite entre développeurs et client.
- Feedback continu sur le code et les fonctionnalités.

### Simplicité
- Ne coder que ce qui est nécessaire **maintenant**.
- Éviter le code inutile ou trop complexe.

### Feedback rapide
- Tests automatisés et intégration continue.
- Détection des problèmes dès qu’ils apparaissent.

### Courage
- Refactoriser le code sans peur.
- Supprimer ou réécrire ce qui est inutile.

### Respect
- Respect des collègues, du client et du code existant.

### Pratiques clés

- **Pair Programming** → deux développeurs sur la même tâche pour partager connaissances et améliorer la qualité.
- **Test-Driven Development (TDD)** → écrire les tests avant le code.
- **Refactoring** → améliorer le code existant sans changer son comportement.
- **Intégration continue** → fusionner le code fréquemment pour détecter rapidement les erreurs.
- **Petites releases fréquentes** → livrer souvent au client pour feedback rapide.
- **Propriété collective du code** → tout le monde peut modifier n’importe quelle partie du code.
- **Coding standards** → conventions de code partagées par l’équipe.

### Essence de XP
- Livrer du logiciel rapidement et de high availability


## 10  MVP (Minimum Viable Product) et MVP Roadmap

### MVP : Définition
- **Minimum Viable Product** → produit avec **le minimum de fonctionnalités permettant de valider une idée** auprès des utilisateurs.
- Objectif : tester rapidement, apprendre et ajuster avant d’investir dans un produit complet.
- Permet de réduire le risque et de concentrer l’effort sur ce qui apporte de la valeur.

### Principes clés
- **Livraison rapide** → produire une version utilisable en peu de temps.
- **Focus sur la valeur** → ne coder que les fonctionnalités essentielles pour les utilisateurs.
- **Feedback utilisateur** → recueillir des retours réels pour améliorer le produit.
- **Itérations courtes** → évoluer par petites versions successives.

###  MVP Roadmap
- **Étape 1 : Identifier le problème et les utilisateurs**  
  - Définir clairement le besoin principal que le MVP va résoudre.
- **Étape 2 : Définir le scope minimal**  
  - Lister les fonctionnalités absolument nécessaires pour tester l’idée.
- **Étape 3 : Construire le MVP**  
  - Développement rapide et livraison aux utilisateurs.
- **Étape 4 : Collecter le feedback**  
  - Analyse des retours pour comprendre ce qui fonctionne et ce qui doit changer.
- **Étape 5 : Prioriser et itérer**  
  - Ajouter ou ajuster les fonctionnalités dans les prochaines versions.
- **Étape 6 : Décider de l’évolution**  
  - Continuer à développer, pivoter ou abandonner selon les résultats.

### Essence de MVP
- Tester rapidement une idée avec **le minimum de fonctionnalités**.
- Apprendre des utilisateurs et **itérer efficacement**.
- Réduire le risque et concentrer les efforts sur la valeur réelle.


## 11 Autres notions utiles pour Agile / maintenance
- Sprint Review / Demo → Montrer le résultat aux parties prenantes.
- Sprint Retrospective → Analyse de ce qui a bien/mal fonctionné, amélioration continue.
- Définition of Done (DoD) → Critères pour qu’une story soit considérée terminée.
- Burndown chart → Graphique pour suivre la progression des tâches dans le sprint.
- Documentation continue → Facilite la maintenance et la transmission aux nouveaux développeurs.
