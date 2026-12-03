
# noVNC — Accès VNC depuis un navigateur

## 1. Présentation
noVNC est un client VNC accessible depuis un navigateur web.

Il permet de contrôler à distance un bureau graphique sans installer de client VNC sur l'ordinateur utilisateur.

Il utilise WebSocket et Websockify pour communiquer avec le serveur VNC.

## 2. Environnement
- Système : Ubuntu 24.04
- Serveur : artemis
- Adresse IP serveur : 192.168.1.36
- Port VNC : 5902
- Port noVNC : 6080

## 3. Prérequis

Le serveur TigerVNC doit être installé et démarré.

Vérifier le port :

```bash
sudo ss -lntp | grep ':5902'
```

Pour cette configuration, VNC doit écouter localement sur :

```text
127.0.0.1:5902
```

## 4. Installation

Installer les dépendances :

```bash
sudo apt update
sudo apt install git python3
```

Télécharger noVNC si le dossier n'existe pas déjà :

```bash
sudo git clone https://github.com/novnc/noVNC.git /opt/noVNC
```

## 5. Démarrage de noVNC

Accéder au dossier :

```bash
cd /opt/noVNC
```

Lancer le proxy :

```bash
sudo ./utils/novnc_proxy --vnc localhost:5902 --listen 6080
```

Laisser le terminal ouvert.

## 6. Connexion depuis le navigateur

Sur le client, ouvrir :

```text
http://192.168.1.36:6080/vnc.html
```

Cliquer sur Connect et saisir le mot de passe VNC.

## 7. Vérification

Sur le serveur :

```bash
pgrep -af 'novnc|websockify'
```

Vérifier les ports :

```bash
sudo ss -lntp | grep -E ':6080|:5902'
```

Tester depuis le client :

```bash
nc -vz 192.168.1.36 6080
```

Résultat attendu :
- La page noVNC est accessible.
- Le navigateur peut se connecter au serveur VNC.
- Le bureau XFCE s'affiche dans le navigateur.

## 8. Sécurité
- Limiter l'accès au port 6080 au réseau autorisé.
- Utiliser HTTPS sur un réseau non fiable.
- Garder le port VNC 5902 accessible uniquement en local.
- Utiliser un mot de passe VNC robuste.

## 9. Dépannage
- Page inaccessible : vérifier que noVNC est démarré.
- Échec de connexion au serveur : vérifier TigerVNC sur le port 5902.
- Port 6080 fermé : vérifier le processus Websockify et le pare-feu.
