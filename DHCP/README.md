# TP DHCP : déploiement et pilotage d'un serveur Kea

TP du cours **Services Réseaux Avancés** (L3 GLSI/DGI, ESP/UCAD, Dr Gueye), Partie II, chapitre 1.

Auteur : El Hadji Malick Diagne

## Objectifs

1. Installer `kea-dhcp4-server` et configurer un subnet avec pool d'adresses et réservation par adresse MAC.
2. Valider la syntaxe (`kea-dhcp4 -t`) puis redémarrer le service.
3. Provoquer une demande d'adresse depuis un client et observer le cycle DORA avec Wireshark.
4. Vérifier que le client dont la MAC est réservée reçoit toujours la même adresse.
5. Basculer le backend vers MySQL (`kea-admin db-init`) et interroger les baux via l'API REST (`lease4-get-all`).

## Architecture du labo

| Élément | Valeur |
|---|---|
| Hyperviseur | VirtualBox |
| Serveur | Ubuntu Server 24.04, Kea 2.4.1 |
| Client | VM Linux sur le même réseau interne |
| Réseau du labo | Réseau interne `labdhcp`, `192.168.10.0/24` |
| IP du serveur | `192.168.10.2/24` (interface `enp0s8`) |
| Passerelle annoncée | `192.168.10.1` |
| Pool DHCP | `192.168.10.100` à `192.168.10.200` |
| IP réservée | `192.168.10.50` |

```
        Internet
           |
        (NAT, enp0s3)
           |
   +----------------+   réseau interne "labdhcp"   +----------------+
   |  SERVEUR Kea   |------------------------------|     CLIENT     |
   | enp0s8         |        192.168.10.0/24       |  DHCP (DORA)   |
   | 192.168.10.2   |                              |                |
   +----------------+                              +----------------+
```

Le serveur a deux cartes : `enp0s3` en NAT (accès à Internet) et `enp0s8` en réseau interne (service DHCP). Le client n'a qu'une carte, sur le réseau interne. Ce montage isole le labo et évite tout conflit avec un autre serveur DHCP (box, routeur).

## Rappel : le cycle DORA

| Étape | Message | Ports UDP | Rôle |
|---|---|---|---|
| 1 | **D**iscover | 68 → 67 (broadcast) | Le client cherche un serveur |
| 2 | **O**ffer | 67 → 68 | Le serveur propose une adresse |
| 3 | **R**equest | 68 → 67 (broadcast) | Le client accepte l'offre |
| 4 | **A**ck | 67 → 68 | Le serveur confirme le bail |

Les quatre paquets partagent le même *Transaction ID*.

## Mise en place

### 1. Réseau du serveur (🖥️ serveur)

Fichier `/etc/netplan/50-lab.yaml` :

```yaml
network:
  version: 2
  ethernets:
    enp0s8:
      addresses: [192.168.10.2/24]
```

```bash
sudo chmod 600 /etc/netplan/50-lab.yaml
sudo netplan apply
ip -br a
```

> Kea ne sert un subnet que si l'interface d'écoute possède une IP **dans ce subnet**.

### 2. Installation de Kea (🖥️ serveur)

```bash
sudo apt install kea-dhcp4-server -y
kea-dhcp4 -V
sudo cp /etc/kea/kea-dhcp4.conf /etc/kea/kea-dhcp4.conf.bak
```

### 3. Configuration (🖥️ serveur)

Relever d'abord la MAC du client (💻 client) : `ip link`, ligne `link/ether`.

Fichier `/etc/kea/kea-dhcp4.conf` :

```json
{
  "Dhcp4": {
    "interfaces-config": {
      "interfaces": [ "enp0s8" ]
    },

    "lease-database": {
      "type": "memfile",
      "persist": true,
      "name": "/var/lib/kea/kea-leases4.csv"
    },

    "valid-lifetime": 3600,
    "renew-timer": 900,
    "rebind-timer": 1800,

    "authoritative": true,

    "subnet4": [
      {
        "id": 1,
        "subnet": "192.168.10.0/24",

        "pools": [
          { "pool": "192.168.10.100 - 192.168.10.200" }
        ],

        "option-data": [
          { "name": "routers", "data": "192.168.10.1" },
          { "name": "domain-name-servers", "data": "1.1.1.1, 8.8.8.8" },
          { "name": "domain-name", "data": "lab.local" }
        ],

        "reservations": [
          {
            "hw-address": "08:00:27:XX:XX:XX",
            "ip-address": "192.168.10.50",
            "hostname": "client-reserve"
          }
        ]
      }
    ]
  }
}
```

Points clés :

- `pools`, `option-data` et `reservations` sont des clés de **même niveau** dans l'objet du subnet.
- `valid-lifetime` est la durée du bail ; `renew-timer` (T1) et `rebind-timer` (T2) déclenchent le renouvellement.
- Un nom d'hôte ne contient que lettres, chiffres et tirets : `client-reserve`, pas `client_reserve`.
- La MAC s'écrit en minuscules, avec des deux-points.

### 4. Validation et démarrage (🖥️ serveur)

```bash
sudo kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
sudo systemctl restart kea-dhcp4-server
sudo systemctl status kea-dhcp4-server
sudo journalctl -u kea-dhcp4-server -f
```

## Tests

### Cycle DORA (💻 client)

```bash
sudo dhclient -r
sudo dhclient -v
ip -br a
```

Capture : Wireshark avec le filtre `bootp`, ou (🖥️ serveur) :

```bash
sudo tcpdump -i enp0s8 -n -e port 67 or port 68
```

On doit voir Discover, Offer, Request et Ack avec le même *Transaction ID*.

### Réservation par MAC (💻 client)

Répéter `dhclient -r` puis `dhclient -v` plusieurs fois : le client doit toujours recevoir `192.168.10.50`. Une machine dont la MAC n'est pas réservée reçoit une adresse du pool (100 à 200).

Les baux sont dans `/var/lib/kea/kea-leases4.csv` (🖥️ serveur), la 2e colonne contient la MAC.

## Backend MySQL

> Prérequis : le binaire `kea-dhcp4` doit être compilé avec le support MySQL. Vérifier avec `kea-dhcp4 -V` : la section `database:` doit lister `MySQL backend`. Avec Kea 2.7 ou plus, le backend est un module séparé (`isc-kea-mysql`) à déclarer dans `hooks-libraries`.

### Base et utilisateur (🖥️ serveur)

```bash
sudo apt install kea-admin mysql-server -y
sudo mysql
```

```sql
CREATE DATABASE kea;
CREATE USER 'kea'@'localhost' IDENTIFIED BY '<mot_de_passe>';
GRANT ALL PRIVILEGES ON kea.* TO 'kea'@'localhost';
SET GLOBAL log_bin_trust_function_creators = 1;
EXIT;
```

### Initialisation du schéma (🖥️ serveur)

```bash
sudo kea-admin db-init mysql -u kea -p '<mot_de_passe>' -n kea
sudo mysql -e "USE kea; SHOW TABLES;"
```

### Bascule de la configuration (🖥️ serveur)

Remplacer le bloc `lease-database` de `kea-dhcp4.conf` :

```json
"lease-database": {
  "type": "mysql",
  "name": "kea",
  "user": "kea",
  "password": "<mot_de_passe>",
  "host": "localhost",
  "port": 3306
},
```

```bash
sudo kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
sudo systemctl restart kea-dhcp4-server
```

### Vérification

Refaire un DORA (💻 client), puis (🖥️ serveur) :

```bash
sudo mysql -e "SELECT INET_NTOA(address) AS ip, HEX(hwaddr) AS mac, hostname FROM kea.lease4;"
```

Le bail du client doit apparaître. Le fichier CSV n'est plus mis à jour.

## API REST (kea-ctrl-agent)

### Configuration (🖥️ serveur)

Dans `kea-dhcp4.conf`, dans l'objet `Dhcp4` :

```json
"control-socket": {
  "socket-type": "unix",
  "socket-name": "/run/kea/kea4-ctrl-socket"
},
"hooks-libraries": [
  { "library": "/usr/lib/x86_64-linux-gnu/kea/hooks/libdhcp_lease_cmds.so" }
],
```

Vérifier le chemin avec `ls /usr/lib/x86_64-linux-gnu/kea/hooks/`.

```bash
sudo apt install kea-ctrl-agent -y
sudo systemctl restart kea-dhcp4-server
sudo systemctl enable --now kea-ctrl-agent
```

### Commandes (🖥️ serveur)

Lister les baux :

```bash
curl -X POST -H "Content-Type: application/json" \
  -d '{ "command": "lease4-get-all", "service": ["dhcp4"] }' \
  http://127.0.0.1:8000
```

Récupérer la configuration active :

```bash
curl -X POST -H "Content-Type: application/json" \
  -d '{ "command": "config-get", "service": ["dhcp4"] }' \
  http://127.0.0.1:8000
```

> `reservation-add` (ajout à chaud) dépend du hook `host_cmds`, absent de la version open source de Kea. Si la commande renvoie une erreur « non supportée », ajouter la réservation dans le JSON puis redémarrer le service.

## Dépannage

| Symptôme | Cause probable | Solution |
|---|---|---|
| Le client boucle sur `DHCPDISCOVER` | Pas d'IP dans le subnet sur l'interface du serveur, réseau interne différent, Kea non redémarré | `ip -br a` sur le serveur, vérifier le nom du réseau interne dans VirtualBox, `systemctl restart kea-dhcp4-server` |
| `kea-dhcp4 -t` signale une erreur de syntaxe | Virgule ou accolade mal placée, `reservations` hors du subnet | Corriger selon la ligne et la colonne indiquées |
| `Access denied for user 'kea'` | Mot de passe du JSON différent de celui du `CREATE USER` | Aligner les deux |
| `not been compiled with support for lease database` | Kea sans backend MySQL | `kea-dhcp4 -V`, réinstaller ou installer `isc-kea-mysql` |
| `lease4-get-all` ne répond pas | Socket ou hook absents de la config | Ajouter `control-socket` et le hook `lease_cmds`, redémarrer |

Logs détaillés : ajouter dans `Dhcp4` un bloc `loggers` avec `"severity": "DEBUG"` et `"debuglevel": 50`, puis `sudo journalctl -u kea-dhcp4-server -f`.

## Captures

Dans un dossier `captures/` : réseau VirtualBox, `ip -br a`, installation de Kea, configuration finale, `kea-dhcp4 -t`, statut du service, les quatre paquets DORA, IP du client réservé, fichier de baux, `SELECT` sur `kea.lease4`, réponse de `lease4-get-all`.

## Conclusion

Kea, successeur officiel d'isc-dhcp-server, conserve les principes du DHCP (DORA, UDP 67/68) tout en apportant une configuration JSON, un backend base de données optionnel et une API REST qui permet de piloter le service à chaud.
