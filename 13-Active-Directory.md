# Active Directory

Les commandes AD sous PowerShell nécessitent le module **ActiveDirectory** (outils RSAT). Les exemples utilisent le domaine fictif `domaine.local`.

## Préparation

| Action | Commande |
|---|---|
| Installer les outils RSAT (Windows 10/11) | `Add-WindowsCapability -Online -Name Rsat.ActiveDirectory.DS-LDS.Tools~~~~0.0.1.0` |
| Importer le module | `Import-Module ActiveDirectory` |
| Vérifier que le module est présent | `Get-Module -ListAvailable ActiveDirectory` |
| Voir les commandes disponibles | `Get-Command -Module ActiveDirectory` |
| Console graphique | `dsa.msc` (Utilisateurs et ordinateurs AD) |

> 💡 Ajouter `-WhatIf` à une commande qui modifie ou supprime (`Remove-ADUser`, `Set-ADUser`, etc.) simule l'action sans l'exécuter.

## Utilisateurs

| Action | Commande |
|---|---|
| Trouver un utilisateur | `Get-ADUser jdupont -Properties *` |
| Recherche par nom | `Get-ADUser -Filter "Name -like '*Dupont*'"` |
| État complet d'un compte | `Get-ADUser jdupont -Properties LockedOut,PasswordExpired,PasswordLastSet,LastLogonDate,Enabled` |
| Créer un utilisateur | voir l'exemple ci-dessous |
| Modifier un attribut | `Set-ADUser jdupont -Title "Technicien" -Department "TI"` |
| Désactiver un compte | `Disable-ADAccount -Identity jdupont` |
| Réactiver un compte | `Enable-ADAccount -Identity jdupont` |
| Déverrouiller un compte | `Unlock-ADAccount -Identity jdupont` |
| Réinitialiser le mot de passe | `Set-ADAccountPassword -Identity jdupont -Reset -NewPassword (Read-Host -AsSecureString "Nouveau mot de passe")` |
| Forcer le changement au prochain login | `Set-ADUser jdupont -ChangePasswordAtLogon $true` |
| Mot de passe qui n'expire jamais | `Set-ADUser jdupont -PasswordNeverExpires $true` |
| Définir la date d'expiration du compte | `Set-ADAccountExpiration -Identity jdupont -DateTime "2027-06-30"` |
| ⚠️ Supprimer un compte | `Remove-ADUser -Identity jdupont` |
| Déplacer vers une autre OU | `Get-ADUser jdupont \| Move-ADObject -TargetPath "OU=TI,DC=domaine,DC=local"` |

**Créer un utilisateur**

```powershell
New-ADUser -Name "Jean Dupont" -GivenName "Jean" -Surname "Dupont" `
  -SamAccountName "jdupont" -UserPrincipalName "jdupont@domaine.local" `
  -Path "OU=Ventes,DC=domaine,DC=local" `
  -AccountPassword (Read-Host -AsSecureString "Mot de passe") `
  -Enabled $true -ChangePasswordAtLogon $true
```

**Créer plusieurs utilisateurs depuis un fichier CSV** (colonnes : `Prenom,Nom,Login`)

```powershell
$mdp = Read-Host -AsSecureString "Mot de passe initial"
Import-Csv utilisateurs.csv | ForEach-Object {
  New-ADUser -Name "$($_.Prenom) $($_.Nom)" -GivenName $_.Prenom -Surname $_.Nom `
    -SamAccountName $_.Login -UserPrincipalName "$($_.Login)@domaine.local" `
    -Path "OU=Ventes,DC=domaine,DC=local" -AccountPassword $mdp `
    -Enabled $true -ChangePasswordAtLogon $true
}
```

## Recherches et rapports

| Action | Commande |
|---|---|
| Comptes verrouillés | `Search-ADAccount -LockedOut` |
| Comptes désactivés | `Search-ADAccount -AccountDisabled -UsersOnly` |
| Mots de passe expirés | `Search-ADAccount -PasswordExpired` |
| Comptes inactifs depuis 90 jours | `Search-ADAccount -AccountInactive -UsersOnly -TimeSpan 90.00:00:00` |
| Utilisateurs d'une OU | `Get-ADUser -Filter * -SearchBase "OU=Ventes,DC=domaine,DC=local"` |
| Exporter vers CSV | `Get-ADUser -Filter * -Properties Department \| Select Name,SamAccountName,Department \| Export-Csv utilisateurs.csv -NoTypeInformation` |
| Origine d'un verrouillage (sur le contrôleur de domaine) | `Get-WinEvent -ComputerName DC01 -FilterHashtable @{LogName='Security';Id=4740} -MaxEvents 10` |

## Groupes

| Action | Commande |
|---|---|
| Trouver un groupe | `Get-ADGroup "Comptabilité"` |
| Membres d'un groupe | `Get-ADGroupMember "Comptabilité"` |
| Membres, sous-groupes inclus | `Get-ADGroupMember "Comptabilité" -Recursive` |
| Groupes d'un utilisateur | `Get-ADPrincipalGroupMembership jdupont \| Select Name` |
| Ajouter un membre | `Add-ADGroupMember -Identity "Comptabilité" -Members jdupont` |
| Retirer un membre | `Remove-ADGroupMember -Identity "Comptabilité" -Members jdupont -Confirm:$false` |
| Créer un groupe | `New-ADGroup -Name "Comptabilité" -GroupScope Global -GroupCategory Security -Path "OU=Groupes,DC=domaine,DC=local"` |
| Copier les groupes d'un utilisateur vers un autre | `Get-ADUser modele -Properties MemberOf \| Select -Expand MemberOf \| Add-ADGroupMember -Members nouveau` |

## Ordinateurs

| Action | Commande |
|---|---|
| Trouver un ordinateur | `Get-ADComputer PC01 -Properties *` |
| Ordinateurs inactifs | `Search-ADAccount -AccountInactive -ComputersOnly -TimeSpan 90.00:00:00` |
| Joindre le domaine | `Add-Computer -DomainName domaine.local -Credential domaine\admin -Restart` |
| Quitter le domaine | `Remove-Computer -UnjoinDomainCredential domaine\admin -Restart` |
| Vérifier la relation d'approbation | `Test-ComputerSecureChannel -Verbose` |
| Réparer la relation d'approbation | `Test-ComputerSecureChannel -Repair -Credential domaine\admin` |
| Réinitialiser le compte machine | `Reset-ComputerMachineAccount` |
| ⚠️ Supprimer un compte ordinateur | `Remove-ADComputer -Identity PC01` |

## Unités d'organisation (OU)

| Action | Commande |
|---|---|
| Lister les OU | `Get-ADOrganizationalUnit -Filter * \| Select Name,DistinguishedName` |
| Créer une OU | `New-ADOrganizationalUnit -Name "Ventes" -Path "DC=domaine,DC=local"` |
| Protéger contre la suppression | `Set-ADOrganizationalUnit -Identity "OU=Ventes,DC=domaine,DC=local" -ProtectedFromAccidentalDeletion $true` |

## Domaine et contrôleurs de domaine

| Action | Commande |
|---|---|
| Infos sur le domaine | `Get-ADDomain` |
| Infos sur la forêt | `Get-ADForest` |
| Liste des contrôleurs de domaine | `Get-ADDomainController -Filter * \| Select Name,IPv4Address,Site` |
| Trouver un contrôleur disponible | `nltest /dsgetdc:domaine.local` |
| Diagnostic complet | `dcdiag /v` |
| Résumé de la réplication | `repadmin /replsummary` |
| Rôles FSMO | `netdom query fsmo` |
| Mon domaine actuel | `$env:USERDNSDOMAIN`, `whoami /fqdn` |
| Mon appartenance aux groupes | `whoami /groups` |

## Stratégies de groupe (GPO)

| Action | Commande |
|---|---|
| Appliquer immédiatement | `gpupdate /force` |
| Résumé des GPO appliquées | `gpresult /r` |
| Rapport HTML détaillé | `gpresult /h rapport.html` |
| Lister toutes les GPO (module GroupPolicy) | `Get-GPO -All` |
| Forcer la mise à jour à distance | `Invoke-GPUpdate -Computer PC01 -Force` |
| Console graphique | `gpmc.msc` |

## DNS, Kerberos et authentification

| Action | Commande |
|---|---|
| Vérifier les enregistrements du domaine | `nslookup -type=SRV _ldap._tcp.dc._msdcs.domaine.local` |
| Résoudre un nom | `Resolve-DnsName PC01.domaine.local` |
| Voir les tickets Kerberos | `klist` |
| Purger les tickets Kerberos | `klist purge` |
| Vérifier l'heure (Kerberos tolère 5 min d'écart) | `w32tm /query /status` |
| Resynchroniser l'heure | `w32tm /resync` |
| Lister les SPN | `setspn -L nom-compte` |

> 💡 Beaucoup de pannes AD viennent du **DNS** (le poste n'utilise pas le DNS du domaine) ou de l'**heure** (écart de plus de 5 minutes avec le contrôleur).

## Commandes CMD classiques (sans module)

| Action | Commande |
|---|---|
| Infos d'un utilisateur du domaine | `net user jdupont /domain` |
| Membres d'un groupe du domaine | `net group "Comptabilité" /domain` |
| Réinitialiser un mot de passe | `net user jdupont * /domain` |
| Ordinateurs du domaine | `net view /domain` |

## Intégration Linux à un domaine AD

| Action | Commande |
|---|---|
| Découvrir le domaine | `realm discover domaine.local` |
| Joindre le domaine | `sudo realm join domaine.local -U admin` |
| Voir l'état | `realm list` |
| Quitter le domaine | `sudo realm leave domaine.local` |
| Infos sur un utilisateur du domaine | `id jdupont@domaine.local` |
| Rechercher dans l'annuaire | `getent passwd jdupont@domaine.local` |
| Obtenir un ticket Kerberos | `kinit jdupont@DOMAINE.LOCAL` |
| Voir les tickets | `klist` |
| Service d'intégration | `sudo systemctl status sssd` |
| Vider le cache SSSD | `sudo sss_cache -E` |
| Requête LDAP | `ldapsearch -x -H ldap://dc01.domaine.local -D "jdupont@domaine.local" -W -b "DC=domaine,DC=local" "(sAMAccountName=jdupont)"` |

## Scénarios de support

**« Mon compte est verrouillé »**

```powershell
Search-ADAccount -LockedOut
Unlock-ADAccount -Identity jdupont
Get-ADUser jdupont -Properties LockedOut,PasswordExpired,PasswordLastSet
```

Si le compte se reverrouille, chercher la source (événement `4740` sur le contrôleur) : souvent un téléphone, un lecteur réseau ou une tâche planifiée avec un ancien mot de passe.

**« Mot de passe oublié »**

```powershell
Set-ADAccountPassword -Identity jdupont -Reset -NewPassword (Read-Host -AsSecureString "Nouveau mot de passe")
Set-ADUser jdupont -ChangePasswordAtLogon $true
Unlock-ADAccount -Identity jdupont
```

Toujours vérifier l'identité de la personne avant de réinitialiser.

**« Je n'ai plus accès au dossier partagé »**

1. `Get-ADPrincipalGroupMembership jdupont | Select Name` : est-il dans le bon groupe ?
2. `Add-ADGroupMember -Identity "NomGroupe" -Members jdupont` si besoin.
3. L'utilisateur ferme sa session et la rouvre (le jeton d'accès n'est mis à jour qu'à la connexion).
4. `gpupdate /force` sur le poste si le lecteur réseau vient d'une GPO.

**« Ce poste ne peut plus se connecter au domaine » (relation d'approbation rompue)**

```powershell
Test-ComputerSecureChannel -Verbose
Test-ComputerSecureChannel -Repair -Credential domaine\admin
```

Si cela échoue : `Reset-ComputerMachineAccount`, ou quitter puis rejoindre le domaine. Vérifier aussi le DNS du poste et l'heure.

**Départ d'un employé**

```powershell
Disable-ADAccount -Identity jdupont
Set-ADUser jdupont -Description "Désactivé le $(Get-Date -Format yyyy-MM-dd) - ticket 1234"
Get-ADUser jdupont | Move-ADObject -TargetPath "OU=Comptes-desactives,DC=domaine,DC=local"
```

Désactiver plutôt que supprimer : on garde l'historique, et la suppression se fait selon la politique de rétention de l'entreprise.
