# Scénarios : gestion des services

Cinq scénarios Linux et cinq scénarios Windows pour apprendre à lister, arrêter, démarrer, réparer, redémarrer et recharger des services. Commandes de référence : [[Processus et services|04-Processus-et-services]].

> ⚠️ Avant d'arrêter un service, savoir à quoi il sert : certains sont indispensables pour rester connecté à la machine (réseau, SSH, bureau à distance). S'entraîner sur une machine virtuelle.

---

# 🐧 Linux

Les exemples utilisent la commande `service` (System V), présente sur la plupart des distributions. Sur les systèmes avec systemd, l'équivalent `systemctl` est indiqué.

## L1. Afficher la liste des services système

**Objectif** : voir quels services existent et lesquels tournent.

```bash
service --status-all
```

Chaque ligne commence par un symbole :

| Symbole | Signification |
|---|---|
| `[ + ]` | Service actif (en cours d'exécution) |
| `[ - ]` | Service inactif (arrêté) |
| `[ ? ]` | État impossible à déterminer |

Filtrer :

```bash
service --status-all | grep '\[ + \]'   # services actifs
service --status-all | grep '\[ - \]'   # services arrêtés
```

**Équivalent systemd**

```bash
systemctl list-units --type=service                  # services chargés
systemctl list-units --type=service --state=running  # seulement les actifs
systemctl list-unit-files --type=service             # tous, avec activation au démarrage
```

## L2. Arrêter et démarrer un service (exemple : `rsyslog`)

**Contexte** : `rsyslog` reçoit les messages des programmes et les écrit dans les fichiers de journaux (`/var/log/syslog`, `auth.log`, etc.).

**1. Vérifier l'état** (tout utilisateur peut le faire)

```bash
service rsyslog status
```

**2. Envoyer un message de test et le retrouver**

```bash
logger "Ceci est un test"
tail /var/log/syslog
```

**3. Arrêter le service** (droits administrateur requis)

```bash
sudo service rsyslog stop
service rsyslog status
```

**4. Envoyer un nouveau message : il n'apparaît pas**

```bash
logger "Test pendant l'arrêt"
tail /var/log/syslog
```

Le message est perdu car plus aucun service ne l'écrit dans le journal.

**5. Redémarrer et vérifier**

```bash
sudo service rsyslog start
service rsyslog status
logger "Test après redémarrage"
tail /var/log/syslog
```

**À retenir** : consulter l'état est libre, mais arrêter ou démarrer demande `sudo`.

**Équivalent systemd** : `systemctl status rsyslog`, `sudo systemctl stop rsyslog`, `sudo systemctl start rsyslog`.

## L3. Résoudre un problème de service défaillant (exemple : `cups`)

**Contexte** : `cups` gère l'impression. Il apparaît arrêté dans la liste et refuse de démarrer.

**1. Repérer le service en échec**

```bash
service --status-all | grep '\[ - \]'
service cups status
```

**2. Chercher la cause** : regarder la configuration

```bash
ls /etc/cups/
```

Constat : il n'y a pas de `cupsd.conf`, mais il existe `cupsd.conf.old`. Le fichier de configuration a été renommé ou supprimé, une copie de sauvegarde existe.

**3. Restaurer la configuration**

```bash
sudo mv /etc/cups/cupsd.conf.old /etc/cups/cupsd.conf
ls /etc/cups/
```

**4. Démarrer et vérifier**

```bash
sudo service cups start
service cups status
```

**Méthode de diagnostic générale pour un service qui ne démarre pas**

| Étape | Commande |
|---|---|
| État du service | `service nom status` ou `systemctl status nom` |
| Journaux du service | `sudo tail -n 50 /var/log/nom/error_log` ou `journalctl -u nom -n 50` |
| Fichier de configuration présent ? | `ls /etc/nom/` |
| Syntaxe de la configuration | `cupsd -t` (cups), `nginx -t`, `apachectl configtest` |
| Droits sur les fichiers | `ls -l /etc/nom/` |
| Port déjà utilisé ? | `sudo ss -tulpn` |
| Espace disque disponible | `df -h` |

## L4. Redémarrer un service après modification de sa configuration

**Contexte** : par défaut, `cups` n'écrit dans son journal d'erreurs que les avertissements et les erreurs. Pour voir plus de détails, on change le niveau de journalisation.

**1. Regarder le répertoire des journaux**

```bash
ls -l /var/log/cups
```

Le fichier `error_log` est vide ou absent : normal tant qu'il n'y a rien à signaler.

**2. Modifier la configuration**

```bash
sudo nano /etc/cups/cupsd.conf
```

Remplacer la ligne `LogLevel warn` par `LogLevel debug`. Enregistrer avec `Ctrl + X`, puis `Y`, puis `Entrée`.

**3. Redémarrer le service pour qu'il relise la configuration**

```bash
sudo service cups restart
```

`restart` équivaut à `stop` puis `start`.

**4. Vérifier**

```bash
ls -l /var/log/cups
tail /var/log/cups/error_log
```

Le fichier contient maintenant beaucoup de messages de débogage.

**Équivalent systemd** : `sudo systemctl restart cups`.

## L5. Recharger un service sans l'interrompre

**Contexte** : remettre le niveau de journalisation à sa valeur normale **sans couper le service**.

**1. Noter l'identifiant du processus**

```bash
pgrep cupsd
```

**2. Modifier la configuration**

```bash
sudo nano /etc/cups/cupsd.conf
```

Remplacer `LogLevel debug` par `LogLevel warn`, puis enregistrer.

**3. Recharger**

```bash
sudo service cups reload
```

**4. Vérifier que le service n'a pas été arrêté**

```bash
service cups status
pgrep cupsd
```

L'identifiant du processus est le même : le service n'a pas redémarré, il a simplement relu sa configuration.

**Équivalent systemd** : `sudo systemctl reload cups`.

### Redémarrer ou recharger ?

| Action | Effet | Quand l'utiliser |
|---|---|---|
| `reload` | Relit la configuration, sans coupure | Changement de configuration simple, service en production |
| `restart` | Arrête puis redémarre (brève coupure) | Le service ne prend pas en compte le changement, ou est bloqué |
| `stop` / `start` | Arrêt puis démarrage manuels | Maintenance, ou quand on veut contrôler l'intervalle |
| `status` | Affiche l'état | Toujours en premier pour diagnostiquer |

---

# 🪟 Windows

Chaque scénario montre l'outil graphique puis la version PowerShell (terminal ouvert en administrateur pour démarrer ou arrêter).

## W1. Afficher la liste des services

**Outil graphique** : `Win + R`, taper `services.msc`, `Entrée` (ou chercher « Services » dans le menu Démarrer).

- Élargir les colonnes pour lire les descriptions.
- Cliquer sur l'en-tête **État** pour regrouper les services en cours d'exécution.
- Clic droit sur un service : les actions non disponibles sont grisées (si le service tourne, **Démarrer** est grisé ; s'il est arrêté, **Arrêter** l'est).
- **Propriétés → onglet Récupération** : comportement en cas de défaillance (redémarrer le service, redémarrer l'ordinateur, exécuter un programme).

**PowerShell**

```powershell
Get-Service                                              # tous les services
Get-Service | Where-Object Status -eq 'Running'          # actifs
Get-Service | Where-Object Status -eq 'Stopped'          # arrêtés
Get-Service wisvc                                        # un service par son Name
Get-Service wisvc | Format-List *                        # toutes les propriétés
```

La sortie contient trois colonnes : `Status`, `Name` (nom court, celui qu'on utilise dans les commandes) et `DisplayName` (nom descriptif).

## W2. Arrêter et démarrer un service

**Outil graphique** : clic droit sur le service → **Arrêter** ou **Démarrer** ; une fenêtre indique la progression.

Exemples d'un laboratoire :

- Arrêter **Themes** (thèmes graphiques) : acceptable sur une machine virtuelle, à éviter sur une vraie machine car l'affichage peut être perturbé.
- Démarrer **Journaux et alertes de performance** (arrêté par défaut), qui collecte des données de performance.

**PowerShell** (exemple avec le service Windows Insider, nom court `wisvc`)

```powershell
Start-Service wisvc
Get-Service wisvc          # Status : Running
Stop-Service wisvc
Get-Service wisvc          # Status : Stopped
```

Ces commandes n'affichent rien quand elles réussissent : c'est `Get-Service` qui confirme le résultat.

**Un même service, plusieurs outils** : le service **Auto Time Zone Updater** (mise à jour automatique du fuseau horaire) peut être activé depuis `services.msc`, mais aussi depuis **Paramètres → Heure et langue → Définir le fuseau horaire automatiquement**. Après avoir changé le paramètre, faire **Actualiser** (clic droit) dans la console Services pour voir le nouvel état.

## W3. Résoudre le cas d'un service désactivé

**Symptôme** : le démarrage échoue avec une erreur, alors que la commande est correcte. Exemple avec le service Carte à puce (`ScardSvr`).

**1. Regarder le type de démarrage**

```powershell
Get-Service ScardSvr | Format-List Name, Status, StartType
```

`StartType : Disabled` : un service désactivé ne peut pas être démarré.

**2. Constater l'échec**

```powershell
Start-Service ScardSvr
```

Un message d'erreur indique que le service ne peut pas être démarré car il est désactivé.

**3. Changer le type de démarrage**

```powershell
Set-Service ScardSvr -StartupType Manual
```

**4. Démarrer et vérifier**

```powershell
Start-Service ScardSvr
Get-Service ScardSvr
```

**Types de démarrage**

| Valeur | Signification |
|---|---|
| `Automatic` | Démarre avec Windows |
| `Manual` | Démarre sur demande (par un utilisateur ou un autre service) |
| `Disabled` | Ne peut pas démarrer tant qu'il n'est pas réactivé |

**Défaillance répétée : action de récupération en ligne de commande**

```powershell
sc.exe qfailure NomDuService
sc.exe failure NomDuService reset= 86400 actions= restart/60000
```

Redémarre le service 60 secondes après une panne.

## W4. Activer une fonctionnalité Windows supplémentaire

**Contexte** : de nombreux rôles et fonctionnalités ne sont pas installés par défaut. En les ajoutant, de nouveaux services apparaissent. Exemple : le serveur web IIS.

**Windows Server**

```powershell
Install-WindowsFeature -Name Web-Server -IncludeManagementTools
```

L'installation prend quelques minutes (téléchargement et installation de composants, barre de progression).

**Windows 10 / 11**

```powershell
Enable-WindowsOptionalFeature -Online -FeatureName IIS-WebServerRole -All
```

**Vérifier que les services IIS existent et fonctionnent**

```powershell
Get-Service W3SVC, IISADMIN
```

(Selon la version, tous les services ne sont pas présents ; `W3SVC` est le service de publication web.)

## W5. Servir un site web avec IIS

**Outil graphique** : chercher « IIS » dans le menu Démarrer pour ouvrir le **Gestionnaire des services Internet (IIS)** (ou `inetmgr`).

1. Développer le nom de la machine, puis cliquer sur **Sites** : seul le site par défaut est listé.
2. Clic droit dans la liste → **Ajouter un site web**.
3. Renseigner :
   - **Nom du site** : au choix
   - **Chemin physique** : le dossier contenant les fichiers du site (par exemple `C:\sites\monsite`)
   - **Liaison** : type `http`, port `80`
4. Laisser cochée l'option de démarrage immédiat, puis **OK**.
5. Tester en ouvrant le navigateur sur `http://localhost` (ou sur l'adresse IP de la machine depuis un autre poste).

**PowerShell**

```powershell
Import-Module WebAdministration
New-Website -Name "MonSite" -PhysicalPath "C:\sites\monsite" -Port 80
Get-Website
```

**Si le site ne démarre pas**

| Problème | Vérification |
|---|---|
| Le port 80 est déjà utilisé (site par défaut) | `Get-NetTCPConnection -LocalPort 80`, puis `Stop-Website "Default Web Site"` ou choisir un autre port |
| Le service web est arrêté | `Get-Service W3SVC` puis `Start-Service W3SVC` |
| Page inaccessible depuis un autre poste | Règle de pare-feu pour le port 80 (`wf.msc`) |
| Erreur « accès refusé » | Droits de lecture du dossier pour le compte IIS (`icacls C:\sites\monsite`) |

**Test en ligne de commande**

```powershell
Invoke-WebRequest http://localhost -UseBasicParsing
```

---

# Correspondances Linux et Windows

| Action | Linux (`service`) | Linux (systemd) | Windows (PowerShell) |
|---|---|---|---|
| Lister les services | `service --status-all` | `systemctl list-units --type=service` | `Get-Service` |
| Voir l'état | `service nom status` | `systemctl status nom` | `Get-Service nom` |
| Démarrer | `sudo service nom start` | `sudo systemctl start nom` | `Start-Service nom` |
| Arrêter | `sudo service nom stop` | `sudo systemctl stop nom` | `Stop-Service nom` |
| Redémarrer | `sudo service nom restart` | `sudo systemctl restart nom` | `Restart-Service nom` |
| Recharger la configuration | `sudo service nom reload` | `sudo systemctl reload nom` | (selon le service ; sinon `Restart-Service`) |
| Activer au démarrage | — | `sudo systemctl enable nom` | `Set-Service nom -StartupType Automatic` |
| Désactiver au démarrage | — | `sudo systemctl disable nom` | `Set-Service nom -StartupType Disabled` |
| Voir les journaux | `/var/log/...` | `journalctl -u nom` | `Get-WinEvent -FilterHashtable @{LogName='System';ProviderName='Service Control Manager'}` |
| Interface graphique | — | — | `services.msc` |

## Méthode générale

1. **Lire l'état** du service avant toute action.
2. **Consulter les journaux** pour comprendre la cause d'un échec ([[Logs et surveillance|08-Logs-et-surveillance]]).
3. **Vérifier la configuration** : fichier présent, syntaxe valide, droits corrects.
4. **Agir** : `reload` si possible, sinon `restart`.
5. **Vérifier** que le service est bien actif après l'action.
6. **Documenter** la cause et la solution dans le ticket.
