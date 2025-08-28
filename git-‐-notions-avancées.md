# Git Avancé 

## Objectifs
- Rebase et interactive rebase (squash, reword, edit…)
- Cherry-pick
- Rollback (reset / revert)
- Merge et résolution de conflits
- Visualisation avancée de l’historique
- Staging par morceaux et stash
- Résolution de merge conflicts

---

## Structure des fichiers
```
git-labo/
│
├─ README.md             # Ce guide
├─ scripts/
│   ├─ 00_setup.sh       # Préparation du repo
│   ├─ 01_rebase.sh      # Exercice Rebase
│   ├─ 02_squash.sh      # Interactive rebase + squash
│   ├─ 03_cherrypick.sh  # Cherry-pick
│   ├─ 04_rollback.sh    # Rollback / revert
│   └─ 05_merge.sh       # Merge et résolution de conflits
```

---

## Préparation du repo – `00_setup.sh`
**Explication** : Crée un repo complet avec branches et commits prêts pour le labo.

```bash
#!/bin/bash
REPO_NAME="advanced-git-lab"
rm -rf $REPO_NAME
mkdir $REPO_NAME
cd $REPO_NAME
git init

echo "Projet Git avancé" > README.md
git add README.md
git commit -m "Initial commit"

echo "ligne1" >> file.txt
git add file.txt
git commit -m "Ajout ligne1"
echo "ligne2" >> file.txt
git add file.txt
git commit -m "Ajout ligne2"

git checkout -b feature1
echo "feature1 ligne1" >> file.txt
git commit -am "feature1: ajout ligne1"
echo "feature1 ligne2" >> file.txt
git commit -am "feature1: ajout ligne2"

git checkout main
git checkout -b feature2
echo "feature2 ligne1" >> file.txt
git commit -am "feature2: ajout ligne1"
echo "feature2 ligne2" >> file.txt
git commit -am "feature2: ajout ligne2"

echo "Repo prêt ! Branches disponibles :"
git branch
git log --oneline --graph --all
```

---

## Rebase – `01_rebase.sh`
**Concept** : Réappliquer les commits d’une branche sur une autre pour garder l’historique linéaire.

```bash
#!/bin/bash
cd advanced-git-lab
git checkout feature1
echo "Avant rebase :"
git log --oneline --graph --all

git rebase main

echo "Après rebase :"
git log --oneline --graph --all
```

### Astuce "1 ligne magique"
Pour combiner la récupération des commits distants et le rebase en une seule ligne :
```bash
git pull --rebase
```
- Récupère les commits distants et rebase vos commits locaux par-dessus
- Historique linéaire sans merge commits inutiles

---

## Interactive Rebase – `02_squash.sh`
**Concept** : Permet de réécrire l’historique pour : squash, reword, edit, drop, fixup et exec.

### Exemple : lancer rebase interactif
```bash
git checkout feature1
git rebase -i HEAD~3
```

### Fichier qui s’ouvre :
```
pick abc123 feature1: ajout ligne1
pick def456 feature1: ajout ligne2
pick ghi789 typo ligne3
```

### Modifications possibles
```
pick abc123 feature1: ajout ligne1       # garder
squash def456 feature1: ajout ligne2    # fusionner avec le précédent
fixup ghi789 typo ligne3                 # fusionner sans garder le message
```
- `reword` → modifier le message du commit
- `edit` → s’arrêter pour modifier le commit
- `exec` → exécuter une commande shell à ce commit
- `drop` → supprimer le commit complètement

Astuce : après squash/fixup, Git ouvrira un fichier pour fusionner les messages de commit.

---

## Cherry-pick – `03_cherrypick.sh`
**Concept** : Appliquer un commit précis d’une branche sur une autre sans merger toute la branche.

```bash
#!/bin/bash
cd advanced-git-lab
git checkout main
git log --oneline feature2   # trouver le commit à cherry-pick
# git cherry-pick <commit-hash>
```

---

## Rollback / Revert – `04_rollback.sh`
**Concept** : Annuler des changements localement ou de façon sécurisée.

```bash
#!/bin/bash
cd advanced-git-lab
git checkout main

# Reset soft : supprime commit, garde staging
# git reset --soft HEAD~1

# Reset hard : supprime commit et modifications
# git reset --hard HEAD~1

# Revert : annule un commit en créant un nouveau commit
# git revert <commit-hash>
```

---

## Merge & conflits – `05_merge.sh`
**Concept** : Combiner deux branches. Les conflits se produisent si les mêmes lignes sont modifiées dans plusieurs branches.

```bash
#!/bin/bash
cd advanced-git-lab
git checkout main
git merge feature2

# Si conflit :
# git status
# git add <file_resolu>
# git merge --continue
```
---

# Guide Git – Résolution des conflits de merge

## Quand survient un conflit
- Git ne peut pas fusionner automatiquement deux branches parce que **les mêmes lignes d’un fichier ont été modifiées** dans les deux branches.
- Git marque les fichiers en conflit avec des marqueurs spéciaux :
```
<<<<<<< HEAD
contenu de notre branche
=======
contenu de l’autre branche
>>>>>>> feature2
```
- Commande utile pour voir les fichiers en conflit :
```bash
git status
```

---

## Options pour gérer les conflits

### a) Résolution manuelle
1. Ouvrir le fichier et choisir ce qu’on garde.
2. Supprimer les marqueurs `<<<<<<<`, `=======`, `>>>>>>>`.
3. Marquer le fichier comme résolu :
```bash
git add <fichier>
```
4. Terminer le merge :
```bash
git commit
```

### b) Accepter une version entière
- **Notre version** :
```bash
git checkout --ours <fichier>
git add <fichier>
```
- **Leur version** :
```bash
git checkout --theirs <fichier>
git add <fichier>
```
- Puis terminer le merge :
```bash
git commit
```

### c) Outils visuels
- Utiliser un merge tool :
```bash
git mergetool
```
- Permet de choisir visuellement ce qu’on garde dans le fichier.

### d) Abandonner le merge
- Si tu veux annuler le merge en cours :
```bash
git merge --abort
```
- Reviens à l’état de la branche avant le merge.

---

## Astuces
- Toujours vérifier avec `git diff` ce qui est en conflit.
- Tester les fichiers après résolution avant de committer.
- Ne jamais oublier de `git add` après avoir résolu un conflit.
- Pour limiter les conflits dans le futur : utiliser `git pull --rebase` pour un historique linéaire.

---
Résumé rapide :
| Situation | Commande |
|-----------|---------|
| Prendre notre version | `git checkout --ours <fichier>` |
| Prendre leur version | `git checkout --theirs <fichier>` |
| Ouvrir un outil visuel | `git mergetool` |
| Annuler le merge | `git merge --abort` |
| Marquer fichier résolu | `git add <fichier>` |


---

## Commandes utiles expliquées

| Commande | Description |
|----------|------------|
| `git log --oneline --graph --all` | Historique graphique |
| `git diff` | Différences non commités |
| `git show <commit>` | Détails d’un commit |
| `git branch -a` | Branches locales et distantes |
| `git switch <branch>` | Changer de branche |
| `git add -p` | Ajouter par morceaux |
| `git stash` | Mettre de côté temporairement des changements |
| `git stash pop` | Remettre les changements stashed |
---

## Résolution des conflits de merge

### Quand survient un conflit
- Git ne peut pas fusionner automatiquement deux branches parce que **les mêmes lignes d’un fichier ont été modifiées** dans les deux branches.
- Git marque les fichiers en conflit avec des marqueurs spéciaux :
```
<<<<<<< HEAD
contenu de notre branche
=======
contenu de l’autre branche
>>>>>>> feature2
```
- Commande utile pour voir les fichiers en conflit :
```bash
git status
```

---

### Options pour gérer les conflits

#### a) Résolution manuelle
1. Ouvrir le fichier et choisir ce qu’on garde.
2. Supprimer les marqueurs `<<<<<<<`, `=======`, `>>>>>>>`.
3. Marquer le fichier comme résolu :
```bash
git add <fichier>
```
4. Terminer le merge :
```bash
git commit
```

#### b) Accepter une version entière
- **Notre version** :
```bash
git checkout --ours <fichier>
git add <fichier>
```
- **Leur version** :
```bash
git checkout --theirs <fichier>
git add <fichier>
```
- Puis terminer le merge :
```bash
git commit
```

#### c) Outils visuels
- Utiliser un merge tool :
```bash
git mergetool
```
- Permet de choisir visuellement ce qu’on garde dans le fichier.

#### d) Abandonner le merge
- Si tu veux annuler le merge en cours :
```bash
git merge --abort
```
- Reviens à l’état de la branche avant le merge.

---

### Astuces
- Toujours vérifier avec `git diff` ce qui est en conflit.
- Tester les fichiers après résolution avant de committer.
- Ne jamais oublier de `git add` après avoir résolu un conflit.
- Pour limiter les conflits dans le futur : utiliser `git pull --rebase` pour un historique linéaire.

---

Résumé rapide :
| Situation | Commande |
|-----------|---------|
| Prendre notre version | `git checkout --ours <fichier>` |
| Prendre leur version | `git checkout --theirs <fichier>` |
| Ouvrir un outil visuel | `git mergetool` |
| Annuler le merge | `git merge --abort` |
| Marquer fichier résolu | `git add <fichier>` |


---

Astuces
- Visualiser l’historique après chaque module
- Comprendre merge vs rebase, reset vs revert, squash vs merge
- Encourager `git log --graph` pour voir les effets en direct
- Simuler conflits et les résoudre pour la pratique

