# Processus et services

## Processus

| Action | Linux | PowerShell / CMD |
|---|---|---|
| Lister les processus | `ps aux` | `Get-Process` |
| Vue interactive | `top`, `htop` | `taskmgr`, `Get-Process \| Sort-Object CPU -Descending \| Select-Object -First 10` |
| Trouver un processus | `pgrep -a nom` | `Get-Process nom` |
| Arrêter par PID | `kill PID` | `Stop-Process -Id PID` |
| ⚠️ Forcer l'arrêt | `kill -9 PID` | `Stop-Process -Id PID -Force`, `taskkill /PID PID /F` |
| Arrêter par nom | `pkill nom`, `killall nom` | `Stop-Process -Name nom` |
| Lancer en arrière-plan | `commande &`, `nohup commande &` | `Start-Job { commande }` puis `Get-Job` |
| Voir les ports par processus | `sudo ss -tulpn` | `Get-NetTCPConnection \| Select-Object LocalPort,OwningProcess` |
| Priorité d'un processus | `renice -n 10 -p PID` | `(Get-Process nom).PriorityClass = 'BelowNormal'` |

## Services

| Action | Linux (systemd) | PowerShell / CMD |
|---|---|---|
| Lister les services | `systemctl list-units --type=service` | `Get-Service` |
| État d'un service | `systemctl status nom` | `Get-Service nom` |
| Démarrer | `sudo systemctl start nom` | `Start-Service nom` |
| Arrêter | `sudo systemctl stop nom` | `Stop-Service nom` |
| Redémarrer | `sudo systemctl restart nom` | `Restart-Service nom` |
| Activer au démarrage | `sudo systemctl enable nom` | `Set-Service nom -StartupType Automatic` |
| Désactiver au démarrage | `sudo systemctl disable nom` | `Set-Service nom -StartupType Disabled` |
| Services en échec | `systemctl --failed` | `Get-Service \| Where-Object {$_.Status -eq 'Stopped' -and $_.StartType -eq 'Automatic'}` |
| Recharger la config sans couper | `sudo systemctl reload nom` | (selon le service) |

## Tâches planifiées

| Action | Linux | PowerShell / CMD |
|---|---|---|
| Lister | `crontab -l` | `Get-ScheduledTask`, `schtasks /query` |
| Éditer / créer | `crontab -e` | `Register-ScheduledTask`, `schtasks /create` |
| Exécuter une tâche maintenant | (lancer le script) | `Start-ScheduledTask -TaskName nom` |

### Format cron

```
* * * * *  commande
│ │ │ │ └─ jour de la semaine (0-7)
│ │ │ └─── mois (1-12)
│ │ └───── jour du mois (1-31)
│ └─────── heure (0-23)
└───────── minute (0-59)
```

Exemple : `30 2 * * 1 /home/user/backup.sh` = tous les lundis à 2 h 30.
