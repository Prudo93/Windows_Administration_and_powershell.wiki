# Système et informations

| Action | Linux | PowerShell / CMD |
|---|---|---|
| Nom de la machine | `hostname` | `hostname` |
| Utilisateur courant | `whoami` | `whoami` |
| Infos système générales | `uname -a` | `systeminfo`, `Get-ComputerInfo` |
| Distribution / version OS | `cat /etc/os-release` | `winver`, `(Get-CimInstance Win32_OperatingSystem).Caption` |
| Version du noyau | `uname -r` | `[System.Environment]::OSVersion` |
| Temps de fonctionnement | `uptime` | `(Get-Date) - (Get-CimInstance Win32_OperatingSystem).LastBootUpTime` |
| Date et heure | `date` | `Get-Date` |
| Processeur | `lscpu` | `Get-CimInstance Win32_Processor` |
| Mémoire RAM | `free -h` | `Get-CimInstance Win32_PhysicalMemory` |
| Numéro de série / BIOS | `sudo dmidecode -s system-serial-number` | `Get-CimInstance Win32_BIOS` |
| Matériel PCI / USB | `lspci`, `lsusb` | `Get-PnpDevice` |
| Variables d'environnement | `printenv` | `Get-ChildItem Env:` |
| Historique des commandes | `history` | `Get-History` |
| Redémarrer | `sudo reboot` | `Restart-Computer` |
| Éteindre | `sudo shutdown -h now` | `Stop-Computer` |
| Programmer un arrêt | `sudo shutdown -h +30` | `shutdown /s /t 1800` |
| Annuler un arrêt programmé | `sudo shutdown -c` | `shutdown /a` |

> 💡 **Support IT** : `systeminfo` (Windows) et `hostnamectl` (Linux) sont les premières commandes à lancer pour identifier une machine.
