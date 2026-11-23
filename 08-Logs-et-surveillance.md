# Logs et surveillance

## Journaux

| Action | Linux | PowerShell / CMD |
|---|---|---|
| Journal système complet | `journalctl` | `Get-WinEvent -LogName System -MaxEvents 50` |
| Erreurs récentes | `journalctl -p err -b` | `Get-WinEvent -FilterHashtable @{LogName='System';Level=2} -MaxEvents 20` |
| Journal d'un service | `journalctl -u nom` | `Get-WinEvent -FilterHashtable @{LogName='Application';ProviderName='nom'}` |
| Suivre en direct | `journalctl -f` | `Get-WinEvent -LogName System -MaxEvents 1` (répéter) |
| Depuis une durée | `journalctl --since "1 hour ago"` | `Get-WinEvent -FilterHashtable @{LogName='System';StartTime=(Get-Date).AddHours(-1)}` |
| Messages du noyau | `dmesg`, `dmesg -T` | (Observateur d'événements) |
| Authentification | `sudo tail /var/log/auth.log` | `Get-WinEvent -FilterHashtable @{LogName='Security';Id=4625} -MaxEvents 10` (échecs de connexion) |
| Connexions échouées | `sudo lastb` | événement `4625` |
| Redémarrages | `last -x reboot` | `Get-WinEvent -FilterHashtable @{LogName='System';Id=6005,6006,41}` |
| Ouvrir l'observateur | — | `eventvwr` |
| Exporter un journal | `journalctl > journal.txt` | `wevtutil epl System system.evtx` |

Fichiers classiques : `/var/log/syslog`, `/var/log/auth.log`, `/var/log/kern.log`, `/var/log/apt/history.log`.

## Surveillance des ressources

| Action | Linux | PowerShell / CMD |
|---|---|---|
| Vue d'ensemble | `top`, `htop` | `taskmgr`, `resmon` |
| Charge CPU | `uptime`, `mpstat` | `Get-Counter '\Processor(_Total)\% Processor Time'` |
| Mémoire | `free -h`, `vmstat 2` | `Get-Counter '\Memory\Available MBytes'` |
| Entrées/sorties disque | `iostat -x 2` | `Get-Counter '\PhysicalDisk(_Total)\% Disk Time'` |
| Trafic réseau | `iftop`, `nload` | `Get-Counter '\Network Interface(*)\Bytes Total/sec'` |
| Top 5 processus gourmands | `ps aux --sort=-%mem \| head -6` | `Get-Process \| Sort-Object WS -Descending \| Select-Object -First 5` |
| Moniteur de performance | — | `perfmon` |

> 💡 Pour un dépannage, filtrer d'abord par niveau (erreur / critique) et par période, sinon le volume de logs est ingérable.
