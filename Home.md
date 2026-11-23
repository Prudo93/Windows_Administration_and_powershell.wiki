# 📘 Mémo des commandes Linux et PowerShell

Aide-mémoire personnel pour le support informatique et l'administration système, classé par catégorie.

## Catégories

1. [[Système et informations|01-Systeme-et-informations]]
2. [[Fichiers et dossiers|02-Fichiers-et-dossiers]]
3. [[Utilisateurs et permissions|03-Utilisateurs-et-permissions]]
4. [[Processus et services|04-Processus-et-services]]
5. [[Réseaux|05-Reseaux]]
6. [[Disques et stockage|06-Disques-et-stockage]]
7. [[Maintenance et dépannage|07-Maintenance-et-depannage]]
8. [[Logs et surveillance|08-Logs-et-surveillance]]
9. [[Paquets et logiciels|09-Paquets-et-logiciels]]
10. [[Scripts et automatisation|10-Scripts-et-automatisation]]
11. [[Scénarios de dépannage|11-Scenarios-de-depannage]]
12. [[Git|12-Git]]
13. [[Active Directory|13-Active-Directory]]

## Conventions

- **Linux** : testé sur Debian/Ubuntu (les différences avec Fedora/RHEL sont indiquées quand utile).
- **PowerShell / CMD** : PowerShell 5.1 ou 7+. Les commandes CMD classiques (`ipconfig`, `sfc`, etc.) sont données quand elles sont plus courantes.
- `sudo` = élévation sous Linux. Sous Windows, lancer le terminal **en administrateur**.
- `⚠️` = commande destructrice ou risquée : vérifier deux fois avant d'exécuter.
- Dans les exemples, remplacer `nom`, `hôte`, `chemin`, etc. par la valeur voulue.

## Astuces générales

| Besoin | Linux | PowerShell / CMD |
|---|---|---|
| Aide sur une commande | `man cmd`, `cmd --help` | `Get-Help cmd -Examples`, `cmd /?` |
| Trouver une commande | `apropos mot` | `Get-Command *mot*` |
| Autocomplétion | `Tab` | `Tab` |
| Annuler une commande | `Ctrl+C` | `Ctrl+C` |
| Effacer l'écran | `clear` | `cls` |
