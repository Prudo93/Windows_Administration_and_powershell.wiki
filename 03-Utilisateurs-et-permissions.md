# Utilisateurs et permissions

## Gestion des comptes locaux

| Action | Linux | PowerShell / CMD |
|---|---|---|
| Liste des utilisateurs | `cat /etc/passwd`, `getent passwd` | `Get-LocalUser` |
| Créer un utilisateur | `sudo adduser nom` | `New-LocalUser -Name nom -Password (Read-Host -AsSecureString)` |
| Supprimer un utilisateur | `sudo deluser nom` | `Remove-LocalUser nom` |
| Changer un mot de passe | `sudo passwd nom` | `net user nom *` |
| Désactiver un compte | `sudo usermod -L nom` | `Disable-LocalUser nom` |
| Réactiver un compte | `sudo usermod -U nom` | `Enable-LocalUser nom` |
| Groupes d'un utilisateur | `groups nom`, `id nom` | `net user nom` |
| Liste des groupes | `cat /etc/group` | `Get-LocalGroup` |
| Ajouter à un groupe admin | `sudo usermod -aG sudo nom` | `Add-LocalGroupMember -Group Administrators -Member nom` |
| Retirer d'un groupe | `sudo gpasswd -d nom groupe` | `Remove-LocalGroupMember -Group groupe -Member nom` |
| Sessions ouvertes | `who`, `w` | `quser` |
| Dernières connexions | `last` | `Get-WinEvent -FilterHashtable @{LogName='Security';Id=4624} -MaxEvents 10` |

## Élévation et changement d'identité

| Action | Linux | PowerShell / CMD |
|---|---|---|
| Exécuter en administrateur | `sudo commande` | `Start-Process powershell -Verb RunAs` |
| Devenir un autre utilisateur | `su - nom` | `runas /user:nom cmd` |
| Devenir root | `sudo -i` | (terminal en administrateur) |

## Permissions sur les fichiers

| Action | Linux | PowerShell / CMD |
|---|---|---|
| Voir les permissions | `ls -l fichier` | `icacls fichier`, `Get-Acl fichier` |
| Changer les permissions | `chmod 755 fichier` | `icacls fichier /grant nom:(R)` |
| Changer le propriétaire | `sudo chown user:groupe fichier` | `takeown /f fichier`, `icacls fichier /setowner nom` |
| Récursif | `chmod -R 755 dossier` | `icacls dossier /grant nom:(OI)(CI)F /T` |

### Rappel `chmod` (notation octale)

| Valeur | Droits | Signification |
|---|---|---|
| 4 | `r--` | lecture |
| 2 | `-w-` | écriture |
| 1 | `--x` | exécution |
| 7 | `rwx` | tout |
| 6 | `rw-` | lecture + écriture |
| 5 | `r-x` | lecture + exécution |

Exemples : `755` = propriétaire tout, autres lecture/exécution. `644` = propriétaire lecture/écriture, autres lecture. `600` = propriétaire seulement.

## Active Directory (module RSAT requis)

Voir la page complète : [[Active Directory|13-Active-Directory]].

| Action | Commande PowerShell |
|---|---|
| Trouver un utilisateur | `Get-ADUser nom -Properties *` |
| Déverrouiller un compte | `Unlock-ADAccount -Identity nom` |
| Réinitialiser un mot de passe | `Set-ADAccountPassword -Identity nom -Reset` |
| Forcer le changement au prochain login | `Set-ADUser nom -ChangePasswordAtLogon $true` |
| Membres d'un groupe | `Get-ADGroupMember "NomGroupe"` |
| Groupes d'un utilisateur | `Get-ADPrincipalGroupMembership nom` |

> 💡 **Support IT** : « compte verrouillé » et « mot de passe oublié » sont parmi les tickets les plus fréquents. Retenir `Unlock-ADAccount` et `Set-ADAccountPassword`.
