# Disques et stockage

| Action | Linux | PowerShell / CMD |
|---|---|---|
| Lister les disques | `lsblk`, `sudo fdisk -l` | `Get-Disk` |
| Partitions | `lsblk -f` | `Get-Partition` |
| Volumes et espace libre | `df -h` | `Get-Volume`, `Get-PSDrive -PSProvider FileSystem` |
| Taille d'un dossier | `du -sh dossier` | `(Get-ChildItem dossier -Recurse \| Measure-Object Length -Sum).Sum / 1GB` |
| Plus gros dossiers | `du -h --max-depth=1 / \| sort -hr \| head` | `Get-ChildItem C:\ -Directory \| ForEach-Object {...}` |
| UUID des partitions | `blkid` | `Get-Volume` |
| Monter un disque | `sudo mount /dev/sdb1 /mnt` | `Add-PartitionAccessPath -DiskNumber 1 -PartitionNumber 1 -AccessPath D:` |
| Démonter | `sudo umount /mnt` | `Remove-PartitionAccessPath` |
| Vérifier le système de fichiers | `sudo fsck /dev/sdb1` | `chkdsk C: /f`, `Repair-Volume -DriveLetter C -Scan` |
| État SMART du disque | `sudo smartctl -a /dev/sda` | `Get-PhysicalDisk`, `Get-StorageReliabilityCounter` |
| Optimiser / défragmenter | (ext4 : rarement nécessaire) | `Optimize-Volume -DriveLetter C -Defrag`, `-ReTrim` pour SSD |
| ⚠️ Formater | `sudo mkfs.ext4 /dev/sdb1` | `Format-Volume -DriveLetter E -FileSystem NTFS` |
| ⚠️ Gestion avancée des partitions | `sudo fdisk`, `parted` | `diskpart` |
| Monter au démarrage | éditer `/etc/fstab` | (géré par lettre de lecteur) |
| Quotas / gros fichiers | `find / -size +500M` | `Get-ChildItem C:\ -Recurse -File \| Where-Object Length -gt 500MB` |

> ⚠️ `mkfs`, `Format-Volume`, `diskpart clean` et `dd` effacent des données. **Toujours** confirmer le bon disque avec `lsblk` / `Get-Disk` avant.

## Cloner / sauvegarder

| Action | Linux | PowerShell / CMD |
|---|---|---|
| Copie synchronisée | `rsync -avh src/ dest/` | `robocopy src dest /E /Z /R:2 /W:5` |
| Miroir (supprime en trop) | `rsync -avh --delete src/ dest/` | `robocopy src dest /MIR` |
| ⚠️ Cloner un disque | `sudo dd if=/dev/sda of=/dev/sdb bs=4M status=progress` | (outil dédié recommandé) |
