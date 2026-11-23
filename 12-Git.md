# Git

Les commandes Git sont identiques sous Linux et sous PowerShell.

## Configuration (une seule fois)

| Action | Commande |
|---|---|
| Définir le nom | `git config --global user.name "Prénom Nom"` |
| Définir l'e-mail | `git config --global user.email "adresse@exemple.com"` |
| Éditeur par défaut | `git config --global core.editor "nano"` (ou `"code --wait"`) |
| Branche par défaut `main` | `git config --global init.defaultBranch main` |
| Voir la configuration | `git config --list` |

## Démarrer

| Action | Commande |
|---|---|
| Créer un dépôt local | `git init` |
| Cloner un dépôt | `git clone https://github.com/compte/depot.git` |
| Cloner dans un dossier précis | `git clone url nom-dossier` |
| Cloner un wiki GitHub | `git clone https://github.com/compte/depot.wiki.git` |
| Lier à un dépôt distant | `git remote add origin url` |
| Voir les dépôts distants | `git remote -v` |

## Cycle de travail quotidien

| Action | Commande |
|---|---|
| Voir l'état | `git status` |
| Ajouter un fichier | `git add fichier` |
| Tout ajouter | `git add .` |
| Valider (commit) | `git commit -m "Message clair"` |
| Ajouter + valider les fichiers déjà suivis | `git commit -am "Message"` |
| Envoyer sur GitHub | `git push` |
| Première fois sur une branche | `git push -u origin nom-branche` |
| Récupérer sans fusionner | `git fetch` |
| Récupérer et fusionner | `git pull` |
| Récupérer en gardant un historique linéaire | `git pull --rebase` |

> 💡 Rythme habituel : `git status` → `git add .` → `git commit -m "..."` → `git push`.

## Historique et comparaison

| Action | Commande |
|---|---|
| Historique complet | `git log` |
| Historique compact | `git log --oneline` |
| Historique avec graphe des branches | `git log --oneline --graph --all` |
| Historique d'un fichier | `git log -p fichier` |
| Qui a modifié chaque ligne | `git blame fichier` |
| Différences non ajoutées | `git diff` |
| Différences ajoutées (staged) | `git diff --staged` |
| Détails d'un commit | `git show identifiant` |

## Branches

| Action | Commande |
|---|---|
| Lister les branches | `git branch` |
| Créer une branche | `git branch nom` |
| Changer de branche | `git switch nom` |
| Créer et changer | `git switch -c nom` |
| Fusionner une branche dans la courante | `git merge nom` |
| Supprimer une branche locale | `git branch -d nom` |
| Supprimer une branche distante | `git push origin --delete nom` |
| Renommer la branche courante | `git branch -m nouveau-nom` |

## Annuler et corriger

| Situation | Commande |
|---|---|
| Annuler les modifications d'un fichier (non ajouté) | `git restore fichier` |
| Retirer un fichier de l'index (garder les modifications) | `git restore --staged fichier` |
| Modifier le dernier message de commit (non poussé) | `git commit --amend -m "Nouveau message"` |
| Annuler un commit en créant un commit inverse (sûr) | `git revert identifiant` |
| ⚠️ Revenir en arrière en gardant les fichiers | `git reset --soft HEAD~1` |
| ⚠️ Revenir en arrière en perdant les modifications | `git reset --hard HEAD~1` |
| ⚠️ Supprimer les fichiers non suivis | `git clean -fd` (faire `git clean -nd` d'abord pour simuler) |
| Retrouver un commit « perdu » | `git reflog` |

> ⚠️ Ne jamais utiliser `git reset --hard` ou `git push --force` sur une branche partagée sans savoir exactement ce qu'on fait.

## Remisage (stash)

| Action | Commande |
|---|---|
| Mettre de côté les modifications | `git stash` |
| Lister les remisages | `git stash list` |
| Reprendre le dernier | `git stash pop` |
| Supprimer le dernier | `git stash drop` |

## Étiquettes (tags)

| Action | Commande |
|---|---|
| Créer une étiquette | `git tag v1.0` |
| Lister | `git tag` |
| Envoyer les étiquettes | `git push --tags` |

## Ignorer des fichiers

Créer un fichier `.gitignore` à la racine :

```
node_modules/
*.log
.env
.DS_Store
```

> ⚠️ Ne jamais committer de mots de passe, clés API ou fichiers `.env`. Si c'est arrivé, changer immédiatement le secret : le supprimer du dépôt ne l'efface pas de l'historique.

## Conflits de fusion

1. `git pull` ou `git merge` signale un conflit.
2. `git status` liste les fichiers en conflit.
3. Ouvrir le fichier et chercher les marqueurs :

```
<<<<<<< HEAD
ma version
=======
leur version
>>>>>>> nom-branche
```

4. Garder la bonne version, supprimer les marqueurs.
5. `git add fichier` puis `git commit`.

Pour abandonner une fusion : `git merge --abort`.

## Erreurs fréquentes

| Message | Cause et solution |
|---|---|
| `Author identity unknown` | Nom et e-mail non configurés : voir « Configuration » |
| `rejected ... non-fast-forward` | Le distant a des commits que tu n'as pas : `git pull --rebase` puis `git push` |
| `src refspec ... does not match any` | Mauvais nom de branche ou aucun commit : `git branch` pour vérifier |
| `fatal: not a git repository` | Pas dans un dossier Git : `cd` au bon endroit ou `git init` |
| `refusing to merge unrelated histories` | Deux historiques indépendants : `git pull origin main --allow-unrelated-histories` |
| `detached HEAD` | Placé sur un commit au lieu d'une branche : `git switch nom-branche` |
| Authentification refusée | Les mots de passe ne sont plus acceptés : utiliser le navigateur (Git Credential Manager) ou un jeton d'accès personnel |

## SSH (alternative à HTTPS)

```bash
ssh-keygen -t ed25519 -C "adresse@exemple.com"
```

Puis copier le contenu de `~/.ssh/id_ed25519.pub` (Linux) ou `$env:USERPROFILE\.ssh\id_ed25519.pub` (Windows) dans **GitHub → Settings → SSH and GPG keys**. Tester avec `ssh -T git@github.com`.
