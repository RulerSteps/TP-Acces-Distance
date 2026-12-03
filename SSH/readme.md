
# SSH — Secure Shell

## 1. Présentation
SSH (Secure Shell) est un protocole qui permet d'administrer un ordinateur à distance de manière sécurisée grâce au chiffrement des communications.

Il permet notamment :
- L'accès à un terminal distant.
- L'exécution de commandes à distance.
- Le transfert de fichiers.
- La création de tunnels sécurisés.

## 2. Environnement
- Système : Ubuntu 24.04
- Serveur : artemis
- Adresse IP serveur : 192.168.1.36
- Adresse IP client : 192.168.1.35
- Port SSH : 22

## 3. Installation du serveur SSH

Sur le serveur :

```bash
sudo apt update
sudo apt install openssh-server
```

Activer le service :

```bash
sudo systemctl enable --now ssh
```

Vérifier son état :

```bash
sudo systemctl status ssh
```

## 4. Connexion depuis le client

Depuis le client :

```bash
ssh artemis@192.168.1.36
```

Saisir le mot de passe du compte utilisateur du serveur.

## 5. Sécurisation par tunnel SSH

Le tunnel SSH permet de faire transiter les communications d'un autre service dans une connexion chiffrée.

Exemple pour sécuriser VNC :

```bash
ssh -L 5902:localhost:5902 artemis@192.168.1.36
```

Garder le terminal ouvert.

Dans Remmina, se connecter ensuite à :

```text
localhost:5902
```

## 6. Vérification

Vérifier que le service écoute sur le port 22 :

```bash
sudo ss -lntp | grep ':22'
```

Résultat attendu :
- Le service SSH est actif.
- Le client peut ouvrir une session distante.
- Le tunnel SSH permet d'accéder au service VNC.

## 7. Sécurité
- Utiliser des mots de passe robustes.
- Privilégier l'authentification par clés SSH.
- Ne pas partager ses identifiants.
- Ne pas fermer le terminal pendant l'utilisation du tunnel.
