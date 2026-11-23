# Scénarios de dépannage

Séquences de commandes à enchaîner selon le problème rapporté par l'utilisateur.

## 1. « Je n'ai plus Internet »

| Étape | Test | Linux | PowerShell / CMD |
|---|---|---|---|
| 1 | Interface active et IP reçue ? | `ip a` | `ipconfig /all` |
| 2 | Passerelle joignable ? | `ping -c 4 192.168.1.1` | `ping 192.168.1.1` |
| 3 | Internet par IP ? | `ping -c 4 8.8.8.8` | `ping 8.8.8.8` |
| 4 | DNS fonctionne ? | `nslookup google.com` | `nslookup google.com` |
| 5 | Renouveler le bail DHCP | `sudo dhclient -r && sudo dhclient` | `ipconfig /release` puis `/renew` |
| 6 | Vider le cache DNS | `resolvectl flush-caches` | `ipconfig /flushdns` |
| 7 | Réinitialiser la pile | `sudo systemctl restart NetworkManager` | `netsh winsock reset` + redémarrage |

**Interprétation** : échec à l'étape 2 = problème local/câble/Wi-Fi ; réussite en 3 mais échec en 4 = problème DNS ; échec en 3 = problème routeur/FAI.

## 2. « Mon PC est lent »

| Étape | Test | Linux | PowerShell / CMD |
|---|---|---|---|
| 1 | Processus gourmands | `top` ou `ps aux --sort=-%cpu \| head` | `Get-Process \| Sort-Object CPU -Descending \| Select-Object -First 10` |
| 2 | Mémoire disponible | `free -h` | `Get-Counter '\Memory\Available MBytes'` |
| 3 | Espace disque | `df -h` | `Get-Volume` |
| 4 | Temps depuis le dernier redémarrage | `uptime` | `(Get-Date) - (Get-CimInstance Win32_OperatingSystem).LastBootUpTime` |
| 5 | Programmes au démarrage | `systemctl list-unit-files --state=enabled` | `Get-CimInstance Win32_StartupCommand` |
| 6 | Santé du disque | `sudo smartctl -a /dev/sda` | `Get-PhysicalDisk` |
| 7 | Nettoyage | `sudo apt autoremove && sudo apt clean` | `cleanmgr`, vider `%TEMP%` |
| 8 | Intégrité système | — | `sfc /scannow` |

## 3. « Mon disque est plein »

| Étape | Linux | PowerShell / CMD |
|---|---|---|
| Voir l'espace | `df -h` | `Get-Volume` |
| Trouver les gros dossiers | `sudo du -h --max-depth=1 / 2>/dev/null \| sort -hr \| head` | `Get-ChildItem C:\ -Directory` + `Measure-Object` |
| Trouver les gros fichiers | `sudo find / -size +500M 2>/dev/null` | `Get-ChildItem C:\ -Recurse -File -ErrorAction SilentlyContinue \| Where-Object Length -gt 500MB` |
| Nettoyer | `sudo apt clean`, `sudo journalctl --vacuum-size=200M` | `cleanmgr`, `Remove-Item $env:TEMP\* -Recurse -Force` |

## 4. « Mon compte est verrouillé / mot de passe oublié »

| Contexte | Commande |
|---|---|
| Compte local Windows | `Enable-LocalUser nom`, `net user nom *` |
| Active Directory | `Unlock-ADAccount -Identity nom` puis `Set-ADAccountPassword -Identity nom -Reset` |
| Forcer le changement au prochain login | `Set-ADUser nom -ChangePasswordAtLogon $true` |
| Linux : réinitialiser | `sudo passwd nom` |
| Linux : déverrouiller | `sudo usermod -U nom`, `sudo faillock --user nom --reset` |

## 5. « Un service ne démarre pas »

| Étape | Linux | PowerShell / CMD |
|---|---|---|
| État du service | `systemctl status nom` | `Get-Service nom` |
| Lire les logs | `journalctl -u nom -n 50` | `Get-WinEvent -FilterHashtable @{LogName='System';ProviderName='Service Control Manager'} -MaxEvents 10` |
| Port déjà utilisé ? | `sudo ss -tulpn \| grep :80` | `Get-NetTCPConnection -LocalPort 80` |
| Vérifier la configuration | `nginx -t`, `apachectl configtest` | (selon le service) |
| Redémarrer | `sudo systemctl restart nom` | `Restart-Service nom` |

## 6. « Je n'arrive pas à imprimer »

| Étape | Linux | PowerShell / CMD |
|---|---|---|
| Voir l'imprimante | `lpstat -p` | `Get-Printer` |
| Voir la file d'attente | `lpstat -o` | `Get-PrintJob -PrinterName "nom"` |
| Réinitialiser le service | `sudo systemctl restart cups` | `Restart-Service Spooler` |
| Purger la file bloquée | `cancel -a` | `Stop-Service Spooler`, vider `C:\Windows\System32\spool\PRINTERS`, `Start-Service Spooler` |
| Imprimante joignable ? | `ping hôte` | `Test-NetConnection hôte -Port 9100` |

## 7. « Le poste ne démarre plus »

| Cause probable | Linux | Windows |
|---|---|---|
| Chargeur de démarrage | `sudo update-grub`, `sudo grub-install /dev/sda` | `bootrec /fixmbr`, `/fixboot`, `/rebuildbcd` |
| Système de fichiers | `sudo fsck /dev/sda1` (depuis un live USB) | `chkdsk C: /f` (depuis l'environnement de récupération) |
| Fichiers système | — | `sfc /scannow /offbootdir=C:\ /offwindir=C:\Windows` |
| Mise à jour défectueuse | `sudo apt install -f` | `DISM /Online /Cleanup-Image /RestoreHealth` |
| Contourner | mode `recovery` dans GRUB | mode sans échec (`F8` / Options avancées) |

## Méthode générale de dépannage

1. **Reproduire** le problème et noter le message exact.
2. **Isoler** : un seul poste ou plusieurs ? depuis quand ? qu'est-ce qui a changé ?
3. **Vérifier les bases** : alimentation, câble, redémarrage, espace disque.
4. **Consulter les logs** ([[Logs et surveillance|08-Logs-et-surveillance]]).
5. **Corriger** une seule chose à la fois et retester.
6. **Documenter** la solution dans le ticket.
