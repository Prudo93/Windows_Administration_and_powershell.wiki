# Périphériques et pilotes

## Lister le matériel

| Action | Linux | PowerShell / CMD |
|---|---|---|
| Gestionnaire de périphériques (graphique) | `gnome-control-center`, `hardinfo` | `devmgmt.msc` |
| Tous les périphériques | `sudo lshw -short` | `Get-PnpDevice` |
| Seulement ceux qui sont branchés | `lsusb`, `lspci` | `Get-PnpDevice -PresentOnly` |
| Périphériques USB | `lsusb`, `lsusb -t` (arborescence) | `Get-PnpDevice -Class USB`, `Get-CimInstance Win32_USBControllerDevice` |
| Périphériques PCI (cartes) | `lspci -k` (avec le pilote utilisé) | `Get-PnpDevice -Class Display,Net,Media` |
| Résumé matériel | `inxi -Fx` (à installer) | `Get-ComputerInfo`, `systeminfo` |
| Détails d'un périphérique | `udevadm info /dev/sdb` | `Get-PnpDeviceProperty -InstanceId "ID"` |
| Périphériques par classe | `ls /sys/class/` | `Get-PnpDevice -Class Bluetooth` (ou `Camera`, `Mouse`, `Keyboard`, `Printer`, `Monitor`) |
| Lister les classes disponibles | — | `Get-PnpDevice \| Select -Unique Class \| Sort Class` |

## Détecter les problèmes

| Action | Linux | PowerShell / CMD |
|---|---|---|
| Périphériques en erreur | `sudo dmesg \| grep -i -E "error\|fail"` | `Get-PnpDevice -Status Error` |
| Avec code d'erreur | — | `pnputil /enum-devices /problem` |
| Messages à la connexion d'un périphérique | `sudo dmesg -w` (puis brancher) | `Get-WinEvent -LogName Microsoft-Windows-Kernel-PnP/Configuration -MaxEvents 20` |
| Journal du noyau récent | `journalctl -k -b` | (Observateur d'événements : `eventvwr`) |
| Périphériques inconnus | `lspci \| grep -i unknown` | `Get-PnpDevice \| Where-Object {$_.Status -eq 'Unknown' -or $_.FriendlyName -eq $null}` |
| Périphériques désactivés | `rfkill list` (Wi-Fi, Bluetooth) | `Get-PnpDevice \| Where-Object Status -eq 'Error'` |

## Activer, désactiver, réinitialiser

| Action | Linux | PowerShell / CMD |
|---|---|---|
| Désactiver un périphérique | `echo 0 \| sudo tee /sys/bus/usb/devices/1-1/authorized` | `Disable-PnpDevice -InstanceId "ID" -Confirm:$false` |
| Réactiver | `echo 1 \| sudo tee /sys/bus/usb/devices/1-1/authorized` | `Enable-PnpDevice -InstanceId "ID" -Confirm:$false` |
| Redémarrer un périphérique | (désactiver puis réactiver) | `Disable-PnpDevice` puis `Enable-PnpDevice` |
| Détecter les changements matériels | `sudo udevadm trigger` | `pnputil /scan-devices` |
| Recharger les règles udev | `sudo udevadm control --reload-rules` | — |
| Débloquer Wi-Fi / Bluetooth | `rfkill unblock all` | `Enable-NetAdapter -Name "Wi-Fi"` |

> 💡 L'`InstanceId` s'obtient avec `Get-PnpDevice \| Select FriendlyName, InstanceId`.

## Pilotes

| Action | Linux | PowerShell / CMD |
|---|---|---|
| Modules (pilotes) chargés | `lsmod` | `driverquery`, `driverquery /v` |
| Pilote utilisé par un périphérique | `lspci -k` | `Get-CimInstance Win32_PnPSignedDriver \| Select DeviceName,DriverVersion,DriverDate` |
| Infos sur un pilote | `modinfo nom_module` | `pnputil /enum-drivers` |
| Charger un module | `sudo modprobe nom_module` | — |
| Décharger un module | `sudo modprobe -r nom_module` | — |
| Pilotes propriétaires recommandés (Ubuntu) | `ubuntu-drivers devices` | — |
| Installer les pilotes recommandés | `sudo ubuntu-drivers autoinstall` | — |
| Installer un pilote | `sudo apt install nom-paquet` | `pnputil /add-driver pilote.inf /install` |
| Désinstaller un pilote | `sudo apt remove nom-paquet` | `pnputil /delete-driver oemXX.inf /uninstall` |
| Pilotes DKMS (modules compilés) | `dkms status` | — |
| Mettre à jour via Windows Update | `sudo apt upgrade` | `Get-WindowsUpdate -Category Drivers` (module `PSWindowsUpdate`) |
| Pilotes signés / non signés | — | `driverquery /si` |
| Restaurer un ancien pilote | réinstaller la version précédente du paquet | Gestionnaire de périphériques → Propriétés → Pilote → **Restaurer le pilote** |

> ⚠️ Décharger un module (`modprobe -r`) ou désinstaller un pilote de carte graphique, de disque ou de réseau peut couper l'accès à la machine. Éviter sur un serveur distant.

## Stockage amovible (clés USB, disques externes)

| Action | Linux | PowerShell / CMD |
|---|---|---|
| Voir les disques | `lsblk`, `lsblk -f` | `Get-Disk`, `Get-Volume` |
| Monter | `sudo mount /dev/sdb1 /mnt` | (montage automatique, sinon `diskpart`) |
| Démonter | `sudo umount /mnt` | — |
| Retrait sécurisé | `sudo umount /mnt && sudo udisksctl power-off -b /dev/sdb` | (icône « Retirer le périphérique en toute sécurité ») |
| Forcer l'écriture avant retrait | `sync` | `Write-VolumeCache -DriveLetter E` |
| Étiquette et UUID | `blkid` | `Get-Volume` |
| Éjecter un CD/DVD | `eject` | `(New-Object -ComObject Shell.Application).Namespace(17).ParseName("D:").InvokeVerb("Eject")` |

> ⚠️ Formater (`mkfs`, `Format-Volume`) efface tout : toujours confirmer le bon disque avec `lsblk` / `Get-Disk`. Voir [[Disques et stockage|06-Disques-et-stockage]].

## Imprimantes et scanners

| Action | Linux | PowerShell / CMD |
|---|---|---|
| Lister les imprimantes | `lpstat -p -d` | `Get-Printer` |
| Imprimante par défaut | `lpstat -d` | `Get-CimInstance Win32_Printer \| Where Default` |
| Pilotes d'imprimante | `lpinfo -m` | `Get-PrinterDriver` |
| Ports d'imprimante | `lpstat -v` | `Get-PrinterPort` |
| File d'impression | `lpstat -o` | `Get-PrintJob -PrinterName "nom"` |
| Vider la file | `cancel -a` | `Get-PrintJob -PrinterName "nom" \| Remove-PrintJob` |
| Redémarrer le service d'impression | `sudo systemctl restart cups` | `Restart-Service Spooler` |
| Ajouter une imprimante réseau | `sudo lpadmin -p nom -E -v ipp://IP/ipp/print -m everywhere` | `Add-Printer -Name "nom" -DriverName "pilote" -PortName "IP_192.168.1.50"` |
| Page de test | `lp /usr/share/cups/data/testprint` | `Get-CimInstance Win32_Printer -Filter "Name='nom'" \| Invoke-CimMethod -MethodName PrintTestPage` |
| Scanners | `scanimage -L` | `Get-PnpDevice -Class Image` |
| Interface web de gestion | `http://localhost:631` | `printmanagement.msc` |

## Affichage, son, clavier et souris

| Action | Linux | PowerShell / CMD |
|---|---|---|
| Carte graphique | `lspci \| grep -i vga` | `Get-CimInstance Win32_VideoController` |
| Écrans connectés | `xrandr` (X11), `wlr-randr` (Wayland) | `Get-CimInstance WmiMonitorID -Namespace root\wmi`, `Get-PnpDevice -Class Monitor` |
| Résolution actuelle | `xrandr \| grep '*'` | `Get-CimInstance Win32_VideoController \| Select CurrentHorizontalResolution,CurrentVerticalResolution` |
| Cartes son | `aplay -l`, `lspci \| grep -i audio` | `Get-CimInstance Win32_SoundDevice` |
| Sorties audio | `pactl list short sinks` | `Get-PnpDevice -Class AudioEndpoint` |
| Régler le volume | `pactl set-sink-volume @DEFAULT_SINK@ 50%` | (panneau de son : `mmsys.cpl`) |
| Clavier | `localectl status` | `Get-CimInstance Win32_Keyboard`, `Get-WinUserLanguageList` |
| Disposition du clavier | `setxkbmap ca` | `Set-WinUserLanguageList` |
| Souris / pavé tactile | `xinput list` | `Get-CimInstance Win32_PointingDevice` |
| Périphériques d'entrée | `cat /proc/bus/input/devices` | `Get-PnpDevice -Class HIDClass` |

## Webcam, Bluetooth, batterie

| Action | Linux | PowerShell / CMD |
|---|---|---|
| Webcam | `v4l2-ctl --list-devices`, `ls /dev/video*` | `Get-PnpDevice -Class Camera,Image` |
| Bluetooth : état | `bluetoothctl show`, `rfkill list bluetooth` | `Get-PnpDevice -Class Bluetooth` |
| Bluetooth : appareils | `bluetoothctl devices` | `Get-PnpDevice -Class Bluetooth \| Select FriendlyName,Status` |
| Bluetooth : redémarrer le service | `sudo systemctl restart bluetooth` | `Restart-Service bthserv` |
| Batterie (portable) | `upower -i /org/freedesktop/UPower/devices/battery_BAT0` | `powercfg /batteryreport` |
| Température et capteurs | `sensors` (paquet `lm-sensors`) | `Get-CimInstance -Namespace root\wmi MSAcpi_ThermalZoneTemperature` |
| Périphériques qui réveillent le PC | `cat /proc/acpi/wakeup` | `powercfg /devicequery wake_armed` |
| Autoriser / interdire le réveil | — | `powercfg /deviceenablewake "nom"`, `powercfg /devicedisablewake "nom"` |

## Matériel réseau (cartes et adaptateurs)

| Action | Linux | PowerShell / CMD |
|---|---|---|
| Cartes réseau | `ip link`, `lspci \| grep -i net` | `Get-NetAdapter`, `Get-NetAdapter -Physical` |
| Pilote de la carte | `ethtool -i eth0` | `Get-NetAdapter \| Select Name,DriverVersion,DriverDate` |
| Vitesse de la liaison | `ethtool eth0 \| grep Speed` | `Get-NetAdapter \| Select Name,LinkSpeed` |
| Pilotes Wi-Fi | `iw dev`, `iwconfig` | `netsh wlan show drivers` |
| Réinitialiser une carte | `sudo ip link set eth0 down && sudo ip link set eth0 up` | `Restart-NetAdapter -Name "Ethernet"` |

Voir aussi [[Réseaux|05-Reseaux]].

## Scénarios de dépannage matériel

**« Mon périphérique USB n'est pas reconnu »**

1. Essayer un autre port et un autre câble (premier réflexe).
2. Linux : `sudo dmesg -w` puis rebrancher, et regarder si le périphérique apparaît dans `lsusb`.
3. Windows : `Get-PnpDevice -Status Error` et `pnputil /enum-devices /problem`.
4. Réinstaller le pilote : `pnputil /scan-devices` ou désinstaller le périphérique dans `devmgmt.msc` puis rebrancher.
5. Désactiver la mise en veille sélective USB dans les options d'alimentation si la clé disparaît au bout d'un moment.

**« Pas de son »**

1. Vérifier la sortie choisie : `Get-PnpDevice -Class AudioEndpoint` (Windows), `pactl list short sinks` (Linux).
2. Windows : `Restart-Service Audiosrv`.
3. Linux : `systemctl --user restart pipewire pipewire-pulse` (ou `pulseaudio -k` selon le système).
4. Réinstaller ou restaurer le pilote audio.

**« Le Bluetooth ou le Wi-Fi a disparu »**

1. Linux : `rfkill list` puis `rfkill unblock all`.
2. Windows : `Get-PnpDevice -Class Bluetooth` et `Restart-Service bthserv`, ou `Restart-NetAdapter -Name "Wi-Fi"`.
3. Vérifier que le mode avion n'est pas actif et que le pilote est présent (`netsh wlan show drivers`).

**« L'écran externe n'est pas détecté »**

1. Vérifier le câble et l'entrée choisie sur l'écran.
2. Windows : `Win + P` pour choisir le mode d'affichage, puis `pnputil /scan-devices`.
3. Linux : `xrandr` pour lister les sorties, `xrandr --output HDMI-1 --auto` pour activer.
4. Mettre à jour le pilote graphique.

**« L'imprimante ne répond plus »**

Voir le scénario correspondant dans [[Scénarios de dépannage|11-Scenarios-de-depannage]] : file d'attente, service d'impression, port et connectivité.

## Méthode générale

1. **Brancher / débrancher** et noter ce qui apparaît (`dmesg -w`, Gestionnaire de périphériques).
2. **Identifier** le matériel : `lsusb` / `lspci` ou `Get-PnpDevice`.
3. **Vérifier le pilote** : présent, à jour, sans erreur.
4. **Consulter les journaux** ([[Logs et surveillance|08-Logs-et-surveillance]]).
5. **Tester ailleurs** (autre port, autre machine) pour isoler la panne matérielle.
