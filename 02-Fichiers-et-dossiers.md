# Fichiers et dossiers

## Navigation et manipulation

| Action | Linux | PowerShell / CMD |
|---|---|---|
| Dossier courant | `pwd` | `Get-Location` (`pwd`) |
| Lister | `ls -la` | `Get-ChildItem -Force` (`dir`, `ls`) |
| Changer de dossier | `cd chemin` | `Set-Location chemin` (`cd`) |
| Créer un dossier | `mkdir -p a/b/c` | `New-Item -ItemType Directory -Path a\b\c` |
| Créer un fichier vide | `touch fichier` | `New-Item fichier -ItemType File` |
| Copier | `cp -r src dest` | `Copy-Item src dest -Recurse` |
| Déplacer / renommer | `mv src dest` | `Move-Item src dest`, `Rename-Item ancien nouveau` |
| Supprimer un fichier | `rm fichier` | `Remove-Item fichier` |
| ⚠️ Supprimer un dossier | `rm -r dossier` | `Remove-Item dossier -Recurse -Force` |
| Afficher un fichier | `cat fichier` | `Get-Content fichier` |
| Début d'un fichier | `head -n 10 fichier` | `Get-Content fichier -TotalCount 10` |
| Fin d'un fichier | `tail -n 10 fichier` | `Get-Content fichier -Tail 10` |
| Suivre un fichier en direct | `tail -f fichier` | `Get-Content fichier -Wait -Tail 10` |
| Éditer | `nano fichier` | `notepad fichier` |
| Lien symbolique | `ln -s cible lien` | `New-Item -ItemType SymbolicLink -Path lien -Target cible` |

## Recherche

| Action | Linux | PowerShell / CMD |
|---|---|---|
| Trouver un fichier par nom | `find / -name "*.log"` | `Get-ChildItem C:\ -Recurse -Filter *.log -ErrorAction SilentlyContinue` |
| Chercher du texte dans des fichiers | `grep -rn "mot" .` | `Get-ChildItem -Recurse \| Select-String "mot"` |
| Compter les lignes | `wc -l fichier` | `(Get-Content fichier).Count` |
| Trier | `sort fichier` | `Get-Content fichier \| Sort-Object` |
| Supprimer les doublons | `sort fichier \| uniq` | `Get-Content fichier \| Sort-Object -Unique` |
| Comparer deux fichiers | `diff a b` | `Compare-Object (Get-Content a) (Get-Content b)` |

## Taille, archives, intégrité

| Action | Linux | PowerShell / CMD |
|---|---|---|
| Taille d'un dossier | `du -sh dossier` | `(Get-ChildItem dossier -Recurse \| Measure-Object Length -Sum).Sum / 1MB` |
| Créer une archive | `tar -czf archive.tar.gz dossier` | `Compress-Archive dossier archive.zip` |
| Extraire une archive | `tar -xzf archive.tar.gz` | `Expand-Archive archive.zip -DestinationPath dest` |
| Zip / unzip | `zip -r a.zip dossier`, `unzip a.zip` | `Compress-Archive`, `Expand-Archive` |
| Somme de contrôle | `sha256sum fichier` | `Get-FileHash fichier -Algorithm SHA256` |

> ⚠️ `rm -rf /` ou `rm -rf *` au mauvais endroit est irréversible. Toujours vérifier avec `pwd` et un `ls` avant.
