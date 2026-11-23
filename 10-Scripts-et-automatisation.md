# Scripts et automatisation

## Bases comparées

| Concept | Bash (Linux) | PowerShell |
|---|---|---|
| Extension | `.sh` | `.ps1` |
| Première ligne | `#!/bin/bash` | (aucune) |
| Rendre exécutable | `chmod +x script.sh` | `Set-ExecutionPolicy RemoteSigned -Scope CurrentUser` |
| Exécuter | `./script.sh` | `.\script.ps1` |
| Variable | `nom="Esvado"` | `$nom = "Esvado"` |
| Afficher | `echo "Bonjour $nom"` | `Write-Host "Bonjour $nom"` |
| Argument | `$1`, `$2` | `$args[0]` ou `param($a, $b)` |
| Saisie | `read -p "Nom : " nom` | `$nom = Read-Host "Nom"` |
| Commentaire | `# texte` | `# texte` |

## Conditions et boucles

**Bash**

```bash
#!/bin/bash
if [ -f "/etc/hosts" ]; then
  echo "Le fichier existe"
else
  echo "Introuvable"
fi

for i in 1 2 3; do
  echo "Itération $i"
done

while read ligne; do
  echo "$ligne"
done < fichier.txt
```

**PowerShell**

```powershell
if (Test-Path "C:\Windows\System32\drivers\etc\hosts") {
    Write-Host "Le fichier existe"
} else {
    Write-Host "Introuvable"
}

foreach ($i in 1..3) {
    Write-Host "Itération $i"
}

Get-Content fichier.txt | ForEach-Object { Write-Host $_ }
```

## Fonctions

```bash
sauvegarde() {
  cp -r "$1" "$2"
}
```

```powershell
function Sauvegarde {
    param($Source, $Destination)
    Copy-Item $Source $Destination -Recurse
}
```

## Redirections et tubes

| Action | Linux | PowerShell / CMD |
|---|---|---|
| Écraser un fichier | `cmd > f.txt` | `cmd > f.txt`, `cmd \| Out-File f.txt` |
| Ajouter à un fichier | `cmd >> f.txt` | `cmd >> f.txt`, `cmd \| Out-File f.txt -Append` |
| Rediriger les erreurs | `cmd 2> err.txt` | `cmd 2> err.txt` |
| Tout rediriger | `cmd &> tout.txt` | `cmd *> tout.txt` |
| Enchaîner | `cmd1 \| cmd2` | `cmd1 \| cmd2` |
| Écran + fichier | `cmd \| tee f.txt` | `cmd \| Tee-Object f.txt` |
| Filtrer | `grep`, `awk`, `sed`, `cut` | `Where-Object`, `Select-Object`, `Select-String` |
| Passer en arguments | `xargs` | `ForEach-Object` |
| Enchaîner si succès | `cmd1 && cmd2` | `cmd1; if ($?) { cmd2 }` |

## Exemples utiles PowerShell

```powershell
# Exporter les services arrêtés en CSV
Get-Service | Where-Object Status -eq 'Stopped' | Export-Csv services.csv -NoTypeInformation

# Top 5 processus par mémoire
Get-Process | Sort-Object WS -Descending | Select-Object -First 5 Name, WS

# Résultat en JSON
Get-Process | Select-Object -First 3 Name, Id | ConvertTo-Json

# Exécuter sur un ordinateur distant
Invoke-Command -ComputerName PC01 -ScriptBlock { Get-Service }
```

## Exemple Bash : sauvegarde quotidienne

```bash
#!/bin/bash
SRC="/home/user/documents"
DEST="/mnt/sauvegarde/$(date +%F)"
mkdir -p "$DEST"
rsync -avh "$SRC/" "$DEST/"
echo "Sauvegarde terminée : $DEST"
```

À planifier avec `crontab -e` : `0 2 * * * /home/user/backup.sh`
