# Réseaux

## Configuration et état

| Action | Linux | PowerShell / CMD |
|---|---|---|
| Voir la config IP | `ip a`, `ip addr` | `Get-NetIPConfiguration`, `ipconfig /all` |
| Interfaces réseau | `ip link` | `Get-NetAdapter` |
| Adresse MAC | `ip link` | `getmac`, `Get-NetAdapter` |
| Passerelle / routes | `ip route` | `Get-NetRoute`, `route print` |
| Serveurs DNS | `resolvectl status`, `cat /etc/resolv.conf` | `Get-DnsClientServerAddress` |
| Activer une interface | `sudo ip link set eth0 up` | `Enable-NetAdapter -Name "Ethernet"` |
| Désactiver une interface | `sudo ip link set eth0 down` | `Disable-NetAdapter -Name "Ethernet"` |
| IP statique | `sudo ip addr add 192.168.1.50/24 dev eth0` | `New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 192.168.1.50 -PrefixLength 24 -DefaultGateway 192.168.1.1` |
| Définir le DNS | (éditer netplan / NetworkManager) | `Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 8.8.8.8` |
| Renouveler le bail DHCP | `sudo dhclient -r && sudo dhclient` | `ipconfig /release` puis `ipconfig /renew` |
| Vider le cache DNS | `resolvectl flush-caches` | `Clear-DnsClientCache`, `ipconfig /flushdns` |
| Table ARP | `ip neigh` | `arp -a` |

## Diagnostic

| Action | Linux | PowerShell / CMD |
|---|---|---|
| Ping | `ping -c 4 8.8.8.8` | `ping 8.8.8.8`, `Test-Connection 8.8.8.8` |
| Ping continu | `ping 8.8.8.8` | `ping -t 8.8.8.8` |
| Tracer la route | `traceroute google.com` | `tracert google.com`, `Test-NetConnection google.com -TraceRoute` |
| Route + pertes par saut | `mtr google.com` | `pathping google.com` |
| Résolution DNS | `dig google.com`, `nslookup google.com` | `Resolve-DnsName google.com`, `nslookup google.com` |
| Tester un port | `nc -zv hôte 443` | `Test-NetConnection hôte -Port 443` |
| Ports en écoute | `ss -tuln` | `Get-NetTCPConnection -State Listen`, `netstat -an` |
| Connexions actives + PID | `sudo ss -tunap` | `netstat -ano` |
| Scanner le réseau local | `nmap -sn 192.168.1.0/24` | (nmap) |
| Capture de paquets | `sudo tcpdump -i eth0` | `pktmon start --capture` |
| IP publique | `curl ifconfig.me` | `Invoke-RestMethod https://ifconfig.me/ip` |
| Whois | `whois domaine.com` | (outil externe) |

## Wi-Fi, pare-feu, partages, accès distant

| Action | Linux | PowerShell / CMD |
|---|---|---|
| Réseaux Wi-Fi disponibles | `nmcli dev wifi list` | `netsh wlan show networks` |
| Profils Wi-Fi enregistrés | `nmcli connection show` | `netsh wlan show profiles` |
| Statut du pare-feu | `sudo ufw status` | `Get-NetFirewallProfile`, `netsh advfirewall show allprofiles` |
| Ouvrir un port | `sudo ufw allow 443/tcp` | `New-NetFirewallRule -DisplayName "HTTPS" -Direction Inbound -Protocol TCP -LocalPort 443 -Action Allow` |
| Règles iptables | `sudo iptables -L -n` | `Get-NetFirewallRule` |
| Télécharger un fichier | `wget url`, `curl -O url` | `Invoke-WebRequest url -OutFile fichier` |
| Connexion SSH | `ssh user@hôte` | `ssh user@hôte` (OpenSSH intégré) |
| Copie sécurisée | `scp fichier user@hôte:/chemin` | `scp fichier user@hôte:/chemin` |
| Bureau à distance | (Remmina, xfreerdp) | `mstsc /v:hôte` |
| Lister les partages | `smbclient -L //hôte` | `Get-SmbShare`, `net view \\hôte` |
| Monter un partage | `sudo mount -t cifs //hôte/partage /mnt/partage` | `net use Z: \\hôte\partage` |

## Réinitialisation de la pile réseau (Windows)

```
netsh winsock reset
netsh int ip reset
ipconfig /flushdns
```

Puis redémarrer la machine.

> 💡 **Ordre de diagnostic classique** : interface (`ip a` / `ipconfig`) → passerelle (`ping`) → Internet par IP (`ping 8.8.8.8`) → DNS (`nslookup`) → port/service (`Test-NetConnection`).
