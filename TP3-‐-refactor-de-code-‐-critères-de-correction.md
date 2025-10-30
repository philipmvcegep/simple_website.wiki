## Critères de correction — Refactor du système de commande et d’inventaire McDo

Ce document détaille les critères d’évaluation du refactor du projet Système de commande et d’inventaire McDo, comprenant le panier, le frontend utilisateur et employé, ainsi que la logique de gestion.


### 1. Fonctionnalités inchangées — 20 %

- Le code refactoré s’exécute comme avant : les fonctionnalités existantes sont entières et fonctionnelles.

- Aucun bug introduit par le refactor.

- Les flux de commande, d’inventaire et de panier fonctionnent comme dans la version originale.

- Les tests ou scénarios d’utilisation produisent les mêmes résultats avant et après le refactor.

**Objectif** : conserver le comportement tout en améliorant la structure du code.

### 2. Nommage clair et évocateur — 20 %

- Les noms de variables, fonctions, classes et fichiers sont cohérents et expressifs.

- Les noms reflètent clairement le rôle ou la responsabilité des éléments de code.

- Pas d’abréviations obscures, de noms génériques ou ambigus.

- La lisibilité du code est améliorée par le choix des noms.

**Objectif** : un code immédiatement compréhensible sans devoir lire toute la logique.



### 3. Séparation claire des logiques Client et Employé — 20 %

- Le code distingue nettement les fonctions côté client (utilisateur) et côté employé (gestion interne).

- Les interfaces, classes ou modules sont responsables d’un seul domaine logique.

- Pas de mélange de logique (ex. : gestion de commande client dans le code d’inventaire employé).

- Architecture claire facilitant l’évolution future du système.

**Objectif** : renforcer la modularité et l’isolation des responsabilités.

### 4. Gestion robuste des erreurs — 20 %

- Le code anticipe et gère les erreurs et exceptions de manière cohérente.

- Utilisation appropriée des try/catch et des exceptions.

- Messages d’erreur clairs et informatifs pour le débogage.

- Le système reste stable en cas d’entrée invalide, de rupture de connexion ou de données manquantes.

**Objectif** : rendre le système plus fiable et résilient.

### 5. Qualité du code orienté objet et principes SOLID — 20 %

- Respect des principes SOLID :

  - S — Responsabilité unique

  - O — Ouvert/Fermé

  - L — Substitution de Liskov

  - I — Ségrégation des interfaces

  - D — Inversion des dépendances

- Bonne utilisation de l’encapsulation, de l’héritage et du polymorphisme.

- Le code est testable, extensible et maintenable.

- La structure reflète une architecture propre et cohérente.

**Objectif** : un code orienté objet solide, clair et évolutif.