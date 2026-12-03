
# VNC — Virtual Network Computing

## 1. Présentation
VNC permet de visualiser et de contrôler à distance le bureau graphique d'un ordinateur.

Dans ce TP, TigerVNC est utilisé comme serveur VNC et Remmina comme client.

## 2. Environnement
- Système : Ubuntu 24.04
- Serveur : artemis
- Adresse IP serveur : 192.168.1.36
- Adresse IP client : 192.168.1.35
- Écran VNC : :2
- Port VNC : 5902

## 3. Installation

Sur le serveur :

```bash
sudo apt update
sudo apt install tigervnc-standalone-server tigervnc-common
```

Installer XFCE :

```bash
sudo apt install xfce4 xfce4-goodies dbus-x11
```

## 4. Configuration du mot de passe

```bash
vncpasswd
```

Définir le mot de passe qui sera demandé lors de la connexion VNC.

## 5. Configuration du bureau XFCE

Créer le fichier de démarrage :

```bash
nano ~/.vnc/xstartup
```

Contenu :

```bash
#!/bin/sh
unset SESSION_MANAGER
unset DBUS_SESSION_BUS_ADDRESS
export XDG_SESSION_TYPE=x11
exec dbus-run-session -- startxfce4
```

Rendre le fichier exécutable :

```bash
chmod 700 ~/.vnc/xstartup
```

## 6. Démarrage du serveur VNC

Pour autoriser les connexions directes depuis le réseau :

```bash
vncserver :2 -localhost no
```

Pour limiter VNC à localhost et utiliser un tunnel SSH ou noVNC :

```bash
vncserver :2 -localhost yes
```

Vérifier :

```bash
vncserver -list
```

```bash
sudo ss -lntp | grep ':5902'
```

## 7. Connexion avec Remmina

Sur le client :

- Protocole : VNC
- Serveur : 192.168.1.36:5902
- Mot de passe : celui défini avec vncpasswd

Pour une connexion par tunnel SSH, utiliser :

```text
localhost:5902
```

## 8. Arrêt du serveur

```bash
vncserver -kill :2
```

## 9. Sécurité
Une connexion VNC directe n'est pas recommandée sur un réseau non fiable.

Il est préférable d'utiliser un tunnel SSH et de limiter VNC à localhost.

## 10. Dépannage
- Écran noir : vérifier le fichier xstartup et les journaux VNC.
- Port occupé : vérifier les sessions VNC actives.
- Écran :1 déjà utilisé : utiliser un autre numéro d'écran, par exemple :2.
