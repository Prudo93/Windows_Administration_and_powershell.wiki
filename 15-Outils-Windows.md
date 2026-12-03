# Raccourcis et outils Windows

Raccourcis clavier, commandes à taper dans **Win + R** (Exécuter), outils réseau, outils de réparation, et commandes CMD classiques pour les fichiers et les processus.

> 💡 Pour la plupart des outils `.msc` et `.cpl`, la même commande fonctionne dans Win + R, dans CMD et dans PowerShell.

## 1. Outils système et administration (raccourcis clavier)

| Raccourci | Outil ouvert |
|---|---|
| `Win + R` | Exécuter |
| `Win + X` | Menu des outils avancés (Gestionnaire de périphériques, Gestion des disques, Terminal administrateur, etc.) |
| `Win + E` | Explorateur de fichiers |
| `Win + I` | Paramètres Windows |
| `Win + S` | Recherche Windows |
| `Win + Pause` | Informations système (page « À propos » selon la version) |
| `Ctrl + Shift + Esc` | Gestionnaire des tâches |
| `Ctrl + Alt + Suppr` | Écran de sécurité (verrouiller, changer de mot de passe, gestionnaire des tâches) |
| `Win + L` | Verrouiller la session |
| `Win + D` | Afficher le bureau |
| `Win + P` | Mode d'affichage (écran externe, projecteur) |
| `Win + V` | Historique du presse-papiers |
| `Win + Shift + S` | Capture d'écran (outil de capture) |
| `Win + Ctrl + Shift + B` | Réinitialiser le pilote graphique (écran noir ou figé) |
| `Win + Tab` | Vue des tâches et bureaux virtuels |

## 2. Outils de gestion et de dépannage

Appuyer sur `Win + R`, saisir la commande, puis `Entrée`.

| Commande | Outil | Usage typique |
|---|---|---|
| `devmgmt.msc` | Gestionnaire de périphériques | Pilotes, périphériques en erreur |
| `diskmgmt.msc` | Gestion des disques | Partitions, lettres de lecteur, nouveau disque |
| `compmgmt.msc` | Gestion de l'ordinateur | Accès centralisé (utilisateurs, partages, journaux) |
| `services.msc` | Services Windows | Démarrer, arrêter, changer le type de démarrage |
| `eventvwr.msc` | Observateur d'événements | Journaux d'erreurs et d'audit |
| `taskschd.msc` | Planificateur de tâches | Tâches automatiques |
| `perfmon` | Moniteur de performances | Compteurs CPU, mémoire, disque, réseau |
| `perfmon /rel` | Moniteur de fiabilité | Historique des plantages |
| `msconfig` | Configuration du système | Démarrage sélectif, mode sans échec |
| `msinfo32` | Informations système | Inventaire matériel et logiciel détaillé |
| `regedit` | Éditeur du Registre | ⚠️ Toujours exporter la clé avant de modifier |
| `resmon` | Moniteur de ressources | Qui utilise le disque, le réseau, la mémoire |
| `lusrmgr.msc` | Utilisateurs et groupes locaux | Absent de Windows Home |
| `gpedit.msc` | Stratégie de groupe locale | Absent de Windows Home |
| `secpol.msc` | Stratégie de sécurité locale | Politique de mots de passe, audit |
| `fsmgmt.msc` | Dossiers partagés | Partages, sessions et fichiers ouverts |
| `certmgr.msc` | Certificats de l'utilisateur | Certificats personnels |
| `printmanagement.msc` | Gestion de l'impression | Imprimantes et pilotes |
| `dxdiag` | Outil de diagnostic DirectX | Carte graphique, son |
| `mdsched` | Diagnostic de la mémoire Windows | Test de la RAM au prochain démarrage |
| `rstrui` | Restauration du système | Revenir à un point de restauration |
| `netplwiz` | Comptes d'utilisateurs avancés | Connexion automatique, comptes locaux |
| `appwiz.cpl` | Programmes et fonctionnalités | Désinstaller un logiciel |
| `optionalfeatures` | Fonctionnalités Windows | Hyper-V, client Telnet, etc. |
| `powercfg.cpl` | Options d'alimentation | Veille, plan d'alimentation |
| `mmsys.cpl` | Paramètres de son | Sorties et entrées audio |
| `main.cpl` | Propriétés de la souris | Souris |
| `timedate.cpl` | Date et heure | Fuseau horaire, synchronisation |

Outils pour un domaine (RSAT) : `dsa.msc` (Utilisateurs et ordinateurs AD), `gpmc.msc` (Stratégies de groupe), `dnsmgmt.msc` (DNS), `dhcpmgmt.msc` (DHCP). Voir [[Active Directory|13-Active-Directory]].

## 3. Outils réseau

| Commande | Outil | Remarque |
|---|---|---|
| `ncpa.cpl` | Connexions réseau (cartes réseau) | Activer, désactiver, propriétés IP |
| `inetcpl.cpl` | Options Internet | Proxy, certificats, paramètres de sécurité |
| `firewall.cpl` | Pare-feu Windows Defender | Activer, désactiver, autoriser une application |
| `wf.msc` | Pare-feu Windows avec fonctions avancées | Règles entrantes et sortantes |
| `mstsc` | Connexion Bureau à distance | `mstsc /v:hôte` |
| `ipconfig` | Configuration IP (CMD) | Commande, pas une fenêtre : à lancer dans un terminal |
| `ms-settings:network` | Paramètres réseau | Se lance avec `start ms-settings:network` |

Détail des commandes réseau : [[Réseaux|05-Reseaux]].

## 4. Outils système et réparation

| Commande | Fonction | Remarque |
|---|---|---|
| `cmd` | Invite de commandes | `Ctrl + Shift + Entrée` pour l'ouvrir en administrateur |
| `powershell` | PowerShell | Idem |
| `wt` | Terminal Windows | Onglets CMD, PowerShell, Linux (WSL) |
| `control` | Panneau de configuration | |
| `cleanmgr` | Nettoyage de disque | Si disponible selon la version |
| `sysdm.cpl` | Propriétés système | Nom de l'ordinateur, domaine, variables d'environnement |
| `mrt` | Outil de suppression de logiciels malveillants | Analyse ponctuelle, ne remplace pas un antivirus |
| `sfc /scannow` | Vérification des fichiers système | Terminal en administrateur |
| `DISM /Online /Cleanup-Image /RestoreHealth` | Réparation de l'image Windows | À lancer si `sfc` échoue |
| `chkdsk C: /f` | Vérification du disque | Demande un redémarrage pour le disque système |
| `winver` | Version de Windows | |
| `systeminfo` | Résumé système dans le terminal | |
| `wsreset` | Réinitialiser le cache du Microsoft Store | |

## 5. Ouvrir les Paramètres directement (`ms-settings:`)

À taper dans Win + R ou après `start` dans un terminal.

| Commande | Page ouverte |
|---|---|
| `ms-settings:windowsupdate` | Windows Update |
| `ms-settings:about` | À propos (nom de l'appareil, version) |
| `ms-settings:network` | Réseau et Internet |
| `ms-settings:bluetooth` | Bluetooth et appareils |
| `ms-settings:printers` | Imprimantes et scanners |
| `ms-settings:storagesense` | Stockage |
| `ms-settings:startupapps` | Applications au démarrage |
| `ms-settings:recovery` | Options de récupération |
| `ms-settings:troubleshoot` | Résolution des problèmes |

## 6. Gestion des fichiers (CMD classique)

Équivalents PowerShell et Linux : [[Fichiers et dossiers|02-Fichiers-et-dossiers]].

| Action | Commande CMD |
|---|---|
| Lister | `dir`, `dir /a` (fichiers cachés), `dir /s` (sous-dossiers) |
| Arborescence | `tree /f` |
| Changer de dossier / de lecteur | `cd chemin`, `cd /d D:\dossier` |
| Créer un dossier | `mkdir dossier` (ou `md`) |
| Copier un fichier | `copy source destination` |
| Copier avec sous-dossiers | `xcopy source destination /E /I /H` |
| Copie robuste (reprise, journal) | `robocopy source destination /E /Z /R:2 /W:5` |
| Déplacer | `move source destination` |
| Renommer | `ren ancien nouveau` |
| Supprimer un fichier | `del fichier` |
| ⚠️ Supprimer un dossier et son contenu | `rmdir /s /q dossier` |
| Afficher un fichier | `type fichier` |
| Afficher page par page | `more fichier` |
| Chercher du texte | `findstr /s /i "mot" *.txt` |
| Trouver l'emplacement d'une commande | `where nom` |
| Voir ou changer les attributs | `attrib`, `attrib +h fichier` (cacher), `attrib -r fichier` |
| Comparer deux fichiers | `fc fichier1 fichier2` |
| Permissions | `icacls fichier` |
| Prendre possession | `takeown /f fichier` |
| Hash d'un fichier | `certutil -hashfile fichier SHA256` |
| Ouvrir l'Explorateur ici | `explorer .` |
| Ouvrir un fichier avec son programme par défaut | `start fichier` |

**Dossiers utiles** (à taper dans la barre d'adresse de l'Explorateur ou Win + R) :

| Saisie | Dossier |
|---|---|
| `%TEMP%` | Fichiers temporaires de l'utilisateur |
| `%APPDATA%` | Données d'application (Roaming) |
| `%LOCALAPPDATA%` | Données d'application locales |
| `%USERPROFILE%` | Dossier de l'utilisateur |
| `shell:startup` | Démarrage de l'utilisateur |
| `shell:common startup` | Démarrage pour tous les utilisateurs |
| `\\hôte\partage` | Partage réseau |

## 7. Gestion des processus (CMD classique)

Équivalents PowerShell et Linux : [[Processus et services|04-Processus-et-services]].

| Action | Commande CMD |
|---|---|
| Lister les processus | `tasklist` |
| Filtrer par nom | `tasklist /fi "imagename eq chrome.exe"` |
| Processus avec leurs services | `tasklist /svc` |
| Processus d'un utilisateur | `tasklist /fi "username eq nom"` |
| Processus ne répondant plus | `tasklist /fi "status eq not responding"` |
| Arrêter par nom | `taskkill /im notepad.exe` |
| ⚠️ Forcer l'arrêt par nom | `taskkill /im notepad.exe /f` |
| ⚠️ Forcer l'arrêt par PID | `taskkill /pid 1234 /f` |
| Arrêter un processus et ses enfants | `taskkill /pid 1234 /t /f` |
| Processus et ports réseau | `netstat -ano` puis `tasklist /fi "pid eq 1234"` |
| Lancer un programme | `start programme.exe` |
| Lancer en administrateur (PowerShell) | `Start-Process programme.exe -Verb RunAs` |
| Gestionnaire des tâches | `taskmgr` |
| Moniteur de ressources | `resmon` |
| Redémarrer l'Explorateur de fichiers figé | `taskkill /im explorer.exe /f` puis `start explorer` |

## 8. Aide-mémoire : quel outil choisir

| Problème | Premier outil |
|---|---|
| Un programme ne répond plus | `Ctrl + Shift + Esc` puis Fin de tâche |
| PC lent | Gestionnaire des tâches, puis `resmon` |
| Périphérique non reconnu | `devmgmt.msc` |
| Service arrêté | `services.msc` |
| Plantage ou écran bleu | `eventvwr.msc`, `perfmon /rel` |
| Pas d'Internet | `ncpa.cpl`, puis `ipconfig /all` |
| Disque plein | Paramètres de stockage, `cleanmgr`, `diskmgmt.msc` |
| Fichiers système corrompus | `sfc /scannow`, puis `DISM` |
| Savoir quel Windows est installé | `winver`, `msinfo32` |
