# Active Directory, DNS, DHCP et GPO (Windows Server)

Mémo des commandes PowerShell pour monter un labo de domaine sur VMware : un contrôleur de domaine (AD DS + DNS + DHCP), un poste client Windows 11, puis les stratégies de groupe (GPO).

> Toutes les commandes se lancent dans **PowerShell en administrateur**.
> Les valeurs (`entreprise.local`, `SRV-PRUDO`, `192.168.40.x`) sont celles du labo : adapte-les à ta configuration.

---

## 1. Architecture du labo

| Machine | Système | Rôle | IP |
|---|---|---|---|
| PC physique (hôte) | Windows | Fait tourner VMware | `192.168.40.1` (carte VMnet8) |
| `SRV-PRUDO` | Windows Server | Contrôleur de domaine : AD DS, DNS, DHCP | `192.168.40.10` (fixe) |
| `Diamant` | Windows 11 | Poste client | `192.168.40.100` (DHCP) |

- **Domaine** : `entreprise.local` (NetBIOS : `ENTREPRISE`)
- **Réseau** : `192.168.40.0/24`, passerelle et DNS du NAT VMware : `192.168.40.2`
- **Étendue DHCP** : `192.168.40.100` à `192.168.40.200`

L'ordre à respecter : **IP fixe → AD DS + DNS → redirecteur DNS → DHCP → utilisateurs → clients → GPO**.

---

## 2. Préparer VMware

1. Faire un **snapshot** de la VM avant de commencer.
2. Mode réseau **NAT (VMnet8)** pour garder l'accès Internet sans toucher au réseau de la maison.
3. Désactiver le DHCP de VMware (sinon deux serveurs DHCP se disputent le réseau) :
   *Edit → Virtual Network Editor → Change Settings → VMnet8 → décocher **Use local DHCP service** → Apply*.

Vérifier l'état actuel du réseau :

```powershell
ipconfig /all
```

Points à lire dans le résultat : `Serveur DHCP`, `Serveurs DNS`, `Suffixe DNS`, `Passerelle par défaut`.

> Le nom d'une machine ne doit **pas contenir de underscore** (`Server_Prudo` est invalide pour AD/DNS). Utiliser un tiret : `SRV-PRUDO`.

---

## 3. Nom et IP statique

```powershell
Rename-Computer -NewName "SRV-PRUDO" -Restart
```

Après le redémarrage :

```powershell
Get-NetAdapter

New-NetIPAddress -InterfaceAlias "Ethernet0" -IPAddress 192.168.40.10 -PrefixLength 24 -DefaultGateway 192.168.40.2
Set-DnsClientServerAddress -InterfaceAlias "Ethernet0" -ServerAddresses 192.168.40.10
```

Le serveur DNS pointe sur **lui-même**, puisqu'il héberge le DNS du domaine.

Si l'adresse existe déjà (DHCP encore actif sur la carte) :

```powershell
Set-NetIPInterface -InterfaceAlias "Ethernet0" -Dhcp Disabled
Remove-NetIPAddress -InterfaceAlias "Ethernet0" -Confirm:$false
```

---

## 4. Active Directory + DNS

```powershell
Install-WindowsFeature AD-Domain-Services, DNS -IncludeManagementTools

Install-ADDSForest `
  -DomainName "entreprise.local" `
  -DomainNetbiosName "ENTREPRISE" `
  -InstallDns `
  -SafeModeAdministratorPassword (Read-Host -AsSecureString "Mot de passe DSRM") `
  -Force
```

Le serveur redémarre seul. Se reconnecter ensuite avec `ENTREPRISE\Administrator`.

### Redirecteur DNS (accès Internet)

```powershell
Add-DnsServerForwarder -IPAddress 192.168.40.2
Get-DnsServerForwarder
```

---

## 5. DHCP

```powershell
Install-WindowsFeature DHCP -IncludeManagementTools

# Autoriser le serveur DHCP dans Active Directory
Add-DhcpServerInDC -DnsName "SRV-PRUDO.entreprise.local" -IPAddress 192.168.40.10

# Créer l'étendue
Add-DhcpServerv4Scope -Name "LAN" -StartRange 192.168.40.100 -EndRange 192.168.40.200 -SubnetMask 255.255.255.0 -State Active

# Options distribuées aux clients
Set-DhcpServerv4OptionValue -ScopeId 192.168.40.0 -Router 192.168.40.2 -DnsServer 192.168.40.10 -DnsDomain "entreprise.local"

# Groupes de sécurité DHCP + redémarrage du service
Add-DhcpServerSecurityGroup
Restart-Service dhcpserver
```

Consulter la configuration :

```powershell
Get-DhcpServerv4Scope
Get-DhcpServerv4Lease -ScopeId 192.168.40.0
```

---

## 6. Vérifications

```powershell
Get-Service NTDS, DNS, DHCPServer
dcdiag /q
nslookup entreprise.local
Get-DhcpServerv4Scope
```

| Test | Résultat attendu |
|---|---|
| `Get-Service NTDS, DNS, DHCPServer` | Les 3 services en `Running` |
| `dcdiag /q` | Aucun message (voir remarque ci-dessous) |
| `nslookup entreprise.local` | Répond avec `192.168.40.10` |
| `Get-DhcpServerv4Scope` | État `Active` |

> Juste après la promotion en contrôleur de domaine, `dcdiag` peut signaler des échecs **DFSREvent** et **SystemLog**. Ils sont normaux : ils disparaissent quand les événements ont plus de 24 heures.

```powershell
dcdiag /test:sysvolcheck /test:netlogons
```

### Vérifier les enregistrements SRV du domaine

Les enregistrements **SRV** permettent aux clients de **trouver les contrôleurs de domaine**. Ils sont créés automatiquement dans la zone DNS lors de la promotion.

```powershell
Resolve-DnsName -Type SRV -Name _ldap._tcp.dc._msdcs.entreprise.local
```

Lecture du résultat :

| Colonne | Signification |
|---|---|
| `Name` | Le service recherché (`_ldap._tcp.dc._msdcs...` = les contrôleurs de domaine LDAP) |
| `Type` | `SRV` : enregistrement de service |
| `TTL` | Durée de validité en cache (en secondes) |
| `NameTarget` | Le **nom du contrôleur de domaine** qui offre le service |
| `Priority` / `Weight` | Ordre de préférence et répartition de charge entre contrôleurs |
| `Port` | `389` = LDAP |

Section `Additional` : l'adresse IP (enregistrement `A`) du contrôleur de domaine.

Avec **un seul** contrôleur, une ligne est attendue : `SRV-PRUDO.entreprise.local`, port `389`, IP `192.168.40.10`. Avec deux contrôleurs (cas d'une entreprise), on voit **deux lignes**, une par contrôleur (`dc1` et `dc2`), ce qui garantit la redondance.

Autres enregistrements utiles :

```powershell
Resolve-DnsName -Type SRV -Name _ldap._tcp.entreprise.local
Resolve-DnsName -Type SRV -Name _kerberos._tcp.entreprise.local
Resolve-DnsName -Type A   -Name SRV-PRUDO.entreprise.local
```

> Si ces enregistrements sont absents, un poste **ne peut pas joindre le domaine** : le problème vient presque toujours du DNS du client (il doit pointer vers `192.168.40.10`).

---

## 7. Unités d'organisation, utilisateurs et groupes

### Unités d'organisation (OU)

```powershell
New-ADOrganizationalUnit -Name "Utilisateurs" -Path "DC=entreprise,DC=local"
New-ADOrganizationalUnit -Name "Postes"       -Path "DC=entreprise,DC=local"
Get-ADOrganizationalUnit -Filter * | Select-Object Name, DistinguishedName
```

### Utilisateurs

```powershell
New-ADUser -Name "Jean Test" -SamAccountName "jtest" -UserPrincipalName "jtest@entreprise.local" `
  -Path "OU=Utilisateurs,DC=entreprise,DC=local" `
  -AccountPassword (Read-Host -AsSecureString "Mot de passe") -Enabled $true
```

Lister les comptes et leur **nom de connexion** (`SamAccountName`) :

```powershell
Get-ADUser -Filter * | Select-Object Name, SamAccountName, UserPrincipalName
```

Gérer un compte :

```powershell
Enable-ADAccount  -Identity jtest
Disable-ADAccount -Identity jtest
Unlock-ADAccount  -Identity jtest
Set-ADAccountPassword -Identity jtest -Reset -NewPassword (Read-Host -AsSecureString "Nouveau mot de passe")
Set-ADUser -Identity jtest -ChangePasswordAtLogon $true
Remove-ADUser -Identity jtest
```

### Groupes

```powershell
New-ADGroup -Name "Comptabilite" -GroupScope Global -GroupCategory Security -Path "OU=Utilisateurs,DC=entreprise,DC=local"
Add-ADGroupMember -Identity "Comptabilite" -Members jtest
Get-ADGroupMember -Identity "Comptabilite"
```

### Ranger les nouveaux postes dans une OU par défaut

Par défaut, un poste joint arrive dans le conteneur `Computers`, où les GPO ne se lient pas. Pour rediriger les nouveaux postes vers l'OU `Postes` :

```cmd
redircmp "OU=Postes,DC=entreprise,DC=local"
```

---

## 8. Joindre un poste client au domaine

### Vérifier le client

```powershell
ipconfig /all
ping 192.168.40.10
nslookup entreprise.local
Test-NetConnection SRV-PRUDO.entreprise.local -Port 389
```

Le client doit avoir : une IP entre `.100` et `.200`, `Serveur DHCP` = `192.168.40.10`, `Serveur DNS` = `192.168.40.10`, suffixe `entreprise.local`.

Si le DHCP de VMware répond encore (`192.168.40.254`) : désactiver son service DHCP (voir §2), puis `ipconfig /release` et `ipconfig /renew`.

### Jonction

```powershell
Add-Computer -DomainName "entreprise.local" -Credential ENTREPRISE\Administrator -Restart
```

Le paramètre `-Credential` désigne le compte du domaine **autorisé à joindre des machines**. Il sert uniquement à autoriser la jonction : on n'est pas connecté avec ce compte.

Version « entreprise » (poste renommé et rangé dans la bonne OU, avec un compte dédié aux jonctions) :

```powershell
Add-Computer -DomainName "entreprise.local" -OUPath "OU=Postes,DC=entreprise,DC=local" -NewName "PC-COMPTA-001" -Credential ENTREPRISE\svc-jonction -Restart
```

Cette version nécessite l'OU `Postes` et le compte `svc-jonction` (avec délégation *Joindre un ordinateur au domaine* sur l'OU).

### Connexion avec un compte du domaine

Écran de connexion → **Autre utilisateur** :

```
ENTREPRISE\jtest
```

ou `jtest@entreprise.local`. Le compte local reste accessible avec `.\NomDuCompte`.

> Le poste doit être joint **avant** de pouvoir se connecter avec un compte du domaine : les comptes n'existent que dans l'annuaire du serveur.
> Windows 11 **Famille** ne peut pas joindre un domaine : il faut Pro, Enterprise ou Education.

### Quitter le domaine

```powershell
Remove-Computer -WorkgroupName "WORKGROUP" -Restart
```

Puis supprimer l'objet ordinateur dans `dsa.msc`.

### Joindre le PC physique (hôte VMware)

Le PC physique utilise le DNS de la box, qui ne connaît pas `entreprise.local`. Rediriger **uniquement ce domaine** vers le serveur :

```powershell
Add-DnsClientNrptRule -Namespace "entreprise.local"  -NameServers "192.168.40.10"
Add-DnsClientNrptRule -Namespace ".entreprise.local" -NameServers "192.168.40.10"
Clear-DnsClientCache

Resolve-DnsName SRV-PRUDO.entreprise.local
Test-NetConnection SRV-PRUDO.entreprise.local -Port 389
Test-NetConnection SRV-PRUDO.entreprise.local -Port 445

Add-Computer -DomainName "entreprise.local" -Credential ENTREPRISE\Administrator -Restart
```

Le paramètre `-Server "SRV-PRUDO.entreprise.local"` est facultatif : il doit contenir le nom du **contrôleur de domaine**, pas celui du poste.

---

## 9. Stratégies de groupe (GPO)

Les GPO appliquent automatiquement des paramètres aux utilisateurs et aux ordinateurs d'un domaine. Elles se **lient à une OU** : elles s'appliquent à tout ce qui s'y trouve.

### Préparer les outils

Sur le contrôleur de domaine, le module `GroupPolicy` s'installe avec la console de gestion :

```powershell
Install-WindowsFeature GPMC
Import-Module GroupPolicy
```

Console graphique : `gpmc.msc` (Gestion des stratégies de groupe).

Poste d'administration Windows 11 (outils RSAT) :

```powershell
Add-WindowsCapability -Online -Name "Rsat.GroupPolicy.Management.Tools~~~~0.0.1.0"
```

### Créer, lier et lister

```powershell
# Créer une GPO (vide)
New-GPO -Name "Restrictions-Utilisateurs" -Comment "GPO de test pour le labo"

# La lier à une OU
New-GPLink -Name "Restrictions-Utilisateurs" -Target "OU=Utilisateurs,DC=entreprise,DC=local" -LinkEnabled Yes

# Lister toutes les GPO
Get-GPO -All | Select-Object DisplayName, GpoStatus, ModificationTime

# Détail d'une GPO
Get-GPO -Name "Restrictions-Utilisateurs"
```

Créer et lier en une seule commande :

```powershell
New-GPO -Name "Restrictions-Utilisateurs" | New-GPLink -Target "OU=Utilisateurs,DC=entreprise,DC=local"
```

### Définir des paramètres

`Set-GPRegistryValue` écrit une valeur de registre dans la GPO.

Exemple 1 : **interdire le Panneau de configuration** aux utilisateurs :

```powershell
Set-GPRegistryValue -Name "Restrictions-Utilisateurs" `
  -Key "HKCU\Software\Microsoft\Windows\CurrentVersion\Policies\Explorer" `
  -ValueName "NoControlPanel" -Type DWord -Value 1
```

Exemple 2 : **imposer un fond d'écran** (le fichier doit être accessible à tous, par exemple sur un partage) :

```powershell
Set-GPRegistryValue -Name "Restrictions-Utilisateurs" `
  -Key "HKCU\Software\Microsoft\Windows\CurrentVersion\Policies\System" `
  -ValueName "Wallpaper" -Type String -Value "\\SRV-PRUDO\Partage\fond.jpg"

Set-GPRegistryValue -Name "Restrictions-Utilisateurs" `
  -Key "HKCU\Software\Microsoft\Windows\CurrentVersion\Policies\System" `
  -ValueName "WallpaperStyle" -Type String -Value "4"
```

Lire ou supprimer un paramètre :

```powershell
Get-GPRegistryValue -Name "Restrictions-Utilisateurs" -Key "HKCU\Software\Microsoft\Windows\CurrentVersion\Policies\Explorer"
Remove-GPRegistryValue -Name "Restrictions-Utilisateurs" -Key "HKCU\Software\Microsoft\Windows\CurrentVersion\Policies\Explorer" -ValueName "NoControlPanel"
```

### Appliquer une GPO sur un poste

Par défaut, un poste rafraîchit ses GPO toutes les **90 minutes environ**. Pour forcer l'application :

```powershell
gpupdate /force
```

Depuis le serveur, sur un poste distant :

```powershell
Invoke-GPUpdate -Computer "Diamant" -Force
```

Certains paramètres demandent de **fermer la session** (utilisateur) ou de **redémarrer** (ordinateur).

### Vérifier ce qui s'applique

Sur le poste client :

```powershell
gpresult /r                      # résumé : GPO appliquées à l'utilisateur et à l'ordinateur
gpresult /r /scope user          # uniquement la partie utilisateur
gpresult /h C:\gpo-rapport.html  # rapport HTML détaillé
```

Depuis le serveur :

```powershell
Get-GPResultantSetOfPolicy -Computer "Diamant" -User "ENTREPRISE\jtest" -ReportType Html -Path C:\rsop.html
Get-GPOReport -Name "Restrictions-Utilisateurs" -ReportType Html -Path C:\gpo-restrictions.html
```

### Héritage, filtrage et ordre

```powershell
# Voir ce qui s'applique à une OU (héritage, GPO liées)
Get-GPInheritance -Target "OU=Utilisateurs,DC=entreprise,DC=local"

# Bloquer l'héritage sur une OU
Set-GPInheritance -Target "OU=Utilisateurs,DC=entreprise,DC=local" -IsBlocked Yes

# Imposer une GPO (elle passe outre le blocage d'héritage)
Set-GPLink -Name "Restrictions-Utilisateurs" -Target "DC=entreprise,DC=local" -Enforced Yes

# Désactiver / réactiver un lien
Set-GPLink -Name "Restrictions-Utilisateurs" -Target "OU=Utilisateurs,DC=entreprise,DC=local" -LinkEnabled No
```

Ordre d'application, du moins prioritaire au plus prioritaire : **Local → Site → Domaine → OU** (la dernière appliquée l'emporte). Mnémotechnique : **LSDOU**.

Limiter une GPO à un groupe (filtrage de sécurité) :

```powershell
# Retirer "Utilisateurs authentifiés" de l'application, puis cibler un groupe
Set-GPPermission -Name "Restrictions-Utilisateurs" -TargetName "Authenticated Users" -TargetType Group -PermissionLevel GpoRead
Set-GPPermission -Name "Restrictions-Utilisateurs" -TargetName "Comptabilite" -TargetType Group -PermissionLevel GpoApply
```

> Conserver le droit de **lecture** (`GpoRead`) pour `Authenticated Users` : sans lui, la GPO peut ne plus s'appliquer correctement.

### Sauvegarder, restaurer, supprimer

```powershell
New-Item -Path C:\SauvegardeGPO -ItemType Directory
Backup-GPO  -Name "Restrictions-Utilisateurs" -Path C:\SauvegardeGPO
Backup-GPO  -All -Path C:\SauvegardeGPO
Restore-GPO -Name "Restrictions-Utilisateurs" -Path C:\SauvegardeGPO

Remove-GPLink -Name "Restrictions-Utilisateurs" -Target "OU=Utilisateurs,DC=entreprise,DC=local"
Remove-GPO    -Name "Restrictions-Utilisateurs"
```

### Dépannage GPO

| Symptôme | Cause probable | Vérification |
|---|---|---|
| La GPO ne s'applique pas | Poste dans `Computers` au lieu d'une OU | `Get-ADComputer Diamant` puis déplacer l'objet |
| La GPO ne s'applique pas | Le DNS du poste ne pointe pas vers le DC | `ipconfig /all` |
| Paramètre non pris en compte | Session pas rafraîchie | `gpupdate /force`, puis déconnexion/reconnexion |
| GPO « liée » mais sans effet | Lien désactivé ou filtrage de sécurité | `Get-GPInheritance`, `Get-GPPermission` |
| Résultat inattendu | Autre GPO plus prioritaire (LSDOU) | `gpresult /r` |

Déplacer un poste dans la bonne OU :

```powershell
Move-ADObject -Identity "CN=DIAMANT,CN=Computers,DC=entreprise,DC=local" -TargetPath "OU=Postes,DC=entreprise,DC=local"
```

---

## 10. Dépannage fréquent

### Alerte rouge dans le Gestionnaire de serveur

**Services (1)** : service automatique arrêté.

```powershell
Get-Service | Where-Object {$_.Status -eq 'Stopped' -and $_.StartType -eq 'Automatic'} | Select-Object Name, DisplayName, StartType
```

Cas courant : **Downloaded Maps Manager** (nom court `MapsBroker`), sans utilité sur un serveur :

```powershell
Set-Service -Name MapsBroker -StartupType Disabled
Get-Service MapsBroker | Select-Object Name, DisplayName, Status, StartType
```

**Events (1)** : événement **41, Kernel-Power** : la machine a redémarré sans arrêt propre (VM éteinte brutalement, hôte en veille ou coupure). Voir le détail :

```powershell
Get-WinEvent -FilterHashtable @{LogName='System'; Id=41} -MaxEvents 3 | Format-List TimeCreated, Message
```

`BugcheckCode = 0` : pas de plantage, simple coupure brutale. L'alerte disparaît après 24 h (ou *clic droit sur Local Server → Configure Event Data*). Éteindre proprement : `Stop-Computer` ou, dans VMware, *Power → Shut Down Guest*.

### Installation de Windows 11 dans la VM

- Erreur « Le PC doit prendre en charge TPM 2.0 » : ajouter un **TPM** à la VM (*Settings → Add → Trusted Platform Module*, firmware UEFI + Secure Boot). La VM doit être chiffrée : choisir l'option qui ne chiffre que les fichiers du TPM.
- Contournement (labo uniquement), à l'écran d'erreur, `Shift + F10` :

```cmd
reg add HKLM\SYSTEM\Setup\LabConfig /v BypassTPMCheck /t REG_DWORD /d 1 /f
reg add HKLM\SYSTEM\Setup\LabConfig /v BypassSecureBootCheck /t REG_DWORD /d 1 /f
reg add HKLM\SYSTEM\Setup\LabConfig /v BypassRAMCheck /t REG_DWORD /d 1 /f
```

- Créer un **compte local** : à l'écran de connexion réseau, `Shift + F10`, puis :

```cmd
OOBE\BYPASSNRO
```

- Ne **pas** retirer l'ISO pendant l'installation. Si « Press any key to boot from CD or DVD... » réapparaît après un redémarrage, ne rien appuyer.
- Ressources minimales : 4 Go de RAM, 2 processeurs, 64 Go de disque.

### Domaine introuvable à la jonction

1. `nslookup entreprise.local` doit répondre avec `192.168.40.10`.
2. `Resolve-DnsName -Type SRV -Name _ldap._tcp.dc._msdcs.entreprise.local` doit renvoyer le contrôleur.
3. `Test-NetConnection SRV-PRUDO.entreprise.local -Port 389` doit afficher `TcpTestSucceeded : True`.
4. Le serveur `SRV-PRUDO` doit être **allumé**.
5. Si la connexion avec un compte du domaine échoue : vérifier le `SamAccountName` (`Get-ADUser -Filter *`), que le compte est activé, et l'heure des machines (Kerberos tolère 5 minutes d'écart).

---

## 11. Bonnes pratiques (en entreprise)

- Le **support informatique** joint les postes, pas l'utilisateur.
- Utiliser un **compte dédié** aux jonctions, avec des droits limités (moindre privilège), plutôt que `Administrator`.
- Un compte d'administration **séparé** du compte de travail quotidien.
- **Convention de nommage** des postes (`PC-COMPTA-001`).
- Toujours ranger les postes dans une **OU** et y lier les GPO.
- Au moins **deux contrôleurs de domaine** pour la redondance.
- Tester une GPO sur une **OU de test** avant de l'appliquer à tout le monde.
- **Sauvegarder** les GPO (`Backup-GPO`) avant toute modification importante.
