
# RDP — Remote Desktop Protocol

## 1. Présentation
RDP (Remote Desktop Protocol) est un protocole permettant d'accéder à distance à un environnement graphique.

Sous Ubuntu, xrdp permet d'accepter les connexions RDP depuis des clients comme Remmina ou le client Bureau à distance de Windows.

## 2. Environnement
- Système : Ubuntu 24.04
- Serveur : artemis
- Adresse IP serveur : 192.168.1.36
- Adresse IP client : 192.168.1.35
- Port RDP : 3389

## 3. Installation

Sur le serveur :

```bash
sudo apt update
sudo apt install xrdp xfce4 xfce4-goodies
```

Activer le service :

```bash
sudo systemctl enable --now xrdp
```

## 4. Configuration de XFCE

Créer le fichier de session :

```bash
echo "startxfce4" > ~/.xsession
```

Redémarrer le service :

```bash
sudo systemctl restart xrdp
```

## 5. Vérification du serveur

Vérifier l'état du service :

```bash
sudo systemctl status xrdp
```

Vérifier le port :

```bash
sudo ss -lntp | grep ':3389'
```

## 6. Connexion depuis le client

Dans Remmina :

- Protocole : RDP
- Serveur : 192.168.1.36:3389
- Nom d'utilisateur : artemis
- Mot de passe : mot de passe du compte Ubuntu

Depuis Windows, ouvrir Connexion Bureau à distance et saisir :

```text
192.168.1.36
```

## 7. Résultat attendu

- Le client affiche l'écran d'authentification.
- L'utilisateur saisit ses identifiants Ubuntu.
- Le bureau graphique XFCE du serveur apparaît.

## 8. Sécurité
- Ne pas exposer directement le port 3389 sur Internet.
- Utiliser un VPN ou un tunnel SSH sur un réseau non fiable.
- Utiliser un mot de passe robuste.
- Limiter les connexions aux utilisateurs autorisés.

## 9. Dépannage
- Connexion refusée : vérifier que xrdp est actif.
- Écran noir : vérifier le fichier ~/.xsession et les journaux.
- Authentification refusée : vérifier les identifiants Ubuntu.
