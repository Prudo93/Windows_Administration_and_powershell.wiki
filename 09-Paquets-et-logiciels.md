# Paquets et logiciels

| Action | apt (Debian/Ubuntu) | dnf (Fedora/RHEL) | winget (Windows) |
|---|---|---|---|
| Mettre à jour l'index | `sudo apt update` | `sudo dnf check-update` | `winget source update` |
| Installer | `sudo apt install paquet` | `sudo dnf install paquet` | `winget install paquet` |
| Mettre à jour tout | `sudo apt upgrade` | `sudo dnf upgrade` | `winget upgrade --all` |
| Désinstaller | `sudo apt remove paquet` | `sudo dnf remove paquet` | `winget uninstall paquet` |
| Désinstaller + config | `sudo apt purge paquet` | — | — |
| Rechercher | `apt search mot` | `dnf search mot` | `winget search mot` |
| Informations | `apt show paquet` | `dnf info paquet` | `winget show paquet` |
| Lister l'installé | `apt list --installed` | `dnf list installed` | `winget list` |
| Nettoyer | `sudo apt autoremove && sudo apt clean` | `sudo dnf autoremove` | — |
| Paquet local | `sudo dpkg -i fichier.deb` | `sudo rpm -i fichier.rpm` | — |

## Autres gestionnaires

| Outil | Exemples |
|---|---|
| Snap (Linux) | `snap install nom`, `snap list`, `snap remove nom` |
| Flatpak (Linux) | `flatpak install nom`, `flatpak update` |
| Chocolatey (Windows) | `choco install nom -y`, `choco upgrade all -y` |
| PowerShell | `Get-Package`, `Install-Module nom`, `Uninstall-Package nom` |
| pip (Python) | `pip install nom`, `pip list`, `pip freeze > requirements.txt` |

## Fichiers de dépôts

- Debian/Ubuntu : `/etc/apt/sources.list` et `/etc/apt/sources.list.d/`
- Fedora/RHEL : `/etc/yum.repos.d/`
