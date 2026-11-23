# Maintenance et dépannage

| Action | Linux | PowerShell / CMD | Quand l'utiliser |
|---|---|---|---|
| Vérifier les fichiers système | `sudo debsums -s` | `sfc /scannow` | Plantages, fichiers système corrompus |
| Réparer l'image système | `sudo apt install --reinstall paquet` | `DISM /Online /Cleanup-Image /RestoreHealth` | `sfc` échoue ou signale des erreurs |
| Mises à jour système | `sudo apt update && sudo apt upgrade -y` | `Get-WindowsUpdate`, `Install-WindowsUpdate` (module `PSWindowsUpdate`) | Maintenance mensuelle |
| Nettoyer les paquets inutiles | `sudo apt autoremove && sudo apt clean` | `cleanmgr` | Manque d'espace disque |
| Vider les fichiers temporaires | `sudo rm -rf /tmp/*` ⚠️ | `Remove-Item $env:TEMP\* -Recurse -Force -ErrorAction SilentlyContinue` | PC lent, disque plein |
| Réduire les logs | `sudo journalctl --vacuum-time=7d` | `wevtutil cl System` ⚠️ | Logs volumineux |
| Forcer les stratégies de groupe | (n/a) | `gpupdate /force` | Poste qui n'applique pas une GPO |
| Voir les GPO appliquées | (n/a) | `gpresult /r` | Diagnostic GPO |
| Pilotes et matériel | `lspci -k`, `lsmod` | `Get-PnpDevice`, `driverquery` | Périphérique non reconnu |
| Mémoire défaillante | `sudo memtester 1G 1` | `mdsched.exe` | Écrans bleus, plantages aléatoires |
| Rapport de batterie | `upower -i /org/freedesktop/UPower/devices/battery_BAT0` | `powercfg /batteryreport` | Portable : autonomie faible |
| Point de restauration | `timeshift --create` | `Checkpoint-Computer -Description "Avant modification"` | Avant une modification risquée |
| Mode sans échec | (mode `recovery` depuis GRUB) | `bcdedit /set {current} safeboot minimal` | Boucle de démarrage, malware |
| Quitter le mode sans échec | (redémarrage normal) | `bcdedit /deletevalue {current} safeboot` | Après le dépannage |
| Réparer le démarrage | `sudo update-grub`, `sudo grub-install /dev/sda` | `bootrec /fixmbr`, `bootrec /fixboot`, `bootrec /rebuildbcd` | Le système ne démarre plus |
| Temps de démarrage | `systemd-analyze blame` | `Get-CimInstance Win32_OperatingSystem \| Select LastBootUpTime` | Démarrage lent |
| Programmes au démarrage | `systemctl list-unit-files --state=enabled` | `Get-CimInstance Win32_StartupCommand` | Démarrage lent |
| Réinitialiser la file d'impression | `sudo systemctl restart cups` | `Restart-Service Spooler` | Impression bloquée |
| Voir les imprimantes | `lpstat -p` | `Get-Printer` | Dépannage impression |
| Inventaire des logiciels | `dpkg -l` | `Get-Package`, `winget list` | Audit d'un poste |

## Checklist de maintenance préventive

1. Mises à jour du système et des logiciels
2. Espace disque disponible (> 15 % libre)
3. État SMART des disques
4. Sauvegardes récentes et testées
5. Antivirus / pare-feu actifs
6. Journaux d'erreurs critiques (voir [[Logs et surveillance|08-Logs-et-surveillance]])
