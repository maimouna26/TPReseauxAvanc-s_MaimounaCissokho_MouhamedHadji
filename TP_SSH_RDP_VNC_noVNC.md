<div align="center">

![Université Cheikh Anta Diop](./media/image1.png)

**École Supérieure Polytechnique de Dakar (ESP)**

Année universitaire 2026-2027

# TP : SSH, RDP, VNC et noVNC

**Étudiants**

Maïmouna Cissokho · Mouhamed Hadji

**Classe :** L3-GLSIB

</div>

---

# Sommaire

- [TP : Mise en place du protocole SSH](#tp--mise-en-place-du-protocole-ssh)
  - [1. Installation de SSH](#1-installation-de-ssh)
  - [2. Connexion SSH depuis le client](#2-connexion-ssh-depuis-le-client)
  - [3. Configuration des clés SSH](#3-configuration-des-clés-ssh)
  - [4. Tunnel SSH en ligne de commande](#4-tunnel-ssh-en-ligne-de-commande)
  - [Conclusion](#conclusion)
- [TP 1 : Configuration et utilisation de RDP](#tp-1--configuration-et-utilisation-de-rdp)
  - [Partie 1 : Activer le Bureau à distance sur le serveur Windows](#partie-1--activer-le-bureau-à-distance-sur-le-serveur-windows)
  - [Partie 2 : Connexion depuis un client Windows](#partie-2--connexion-depuis-un-client-windows)
  - [Partie 3 : Connexion depuis un client Linux](#partie-3--connexion-depuis-un-client-linux)
  - [Partie 4 : RDP sous VirtualBox](#partie-4--rdp-sous-virtualbox)
- [TP 2 : Configuration et utilisation de VNC](#tp-2--configuration-et-utilisation-de-vnc)
  - [Partie 1 : Installation et configuration du serveur VNC](#partie-1--installation-et-configuration-du-serveur-vnc)
  - [Partie 2 : Connexion depuis une machine cliente](#partie-2--connexion-depuis-une-machine-cliente)
  - [Partie 3 : Sécurisation de la connexion VNC avec un tunnel SSH](#partie-3--sécurisation-de-la-connexion-vnc-avec-un-tunnel-ssh)
- [TP : Mise en place d'un accès noVNC pour le contrôle à distance via un navigateur web](#tp--mise-en-place-dun-accès-novnc-pour-le-contrôle-à-distance-via-un-navigateur-web)
  - [Étape 1 : Installation du serveur VNC et de noVNC](#étape-1--installation-du-serveur-vnc-et-de-novnc)
  - [Étape 2 : Configuration du serveur VNC](#étape-2--configuration-du-serveur-vnc)
  - [Étape 3 : Lancer noVNC et configurer le service web](#étape-3--lancer-novnc-et-configurer-le-service-web)
  - [Étape 4 : Sécurisation de la connexion avec un tunnel SSH (optionnel)](#étape-4--sécurisation-de-la-connexion-avec-un-tunnel-ssh-optionnel)
  - [Étape 5 : Tests et vérification](#étape-5--tests-et-vérification)

---

# TP : Mise en place du protocole SSH

**Objectif :** comprendre comment utiliser SSH pour sécuriser l'accès à une machine distante.

### Environnements utilisés

|                 |                                                                                              |                                                                             |
|-----------------|----------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------|
|                 | **Maïmouna**                                                                                 | **Mouhamed**                                                                |
| **Serveur SSH** | Machine virtuelle Kali Linux (hostname kali), adresse IP **192.168.1.194**, utilisateur kali | Machine virtuelle Ubuntu, adresse IP **192.168.1.12**, utilisateur Mouhamed |
| **Client SSH**  | PC Windows (PowerShell), adresse IP 192.168.1.246, utilisateur maimo                         | PC Windows (PowerShell), adresse IP 192.168.1.7, utilisateur mouha          |

## 1. Installation de SSH

Sur la machine Linux (serveur), nous avons installé et activé le serveur SSH avec les commandes suivantes :

```
sudo apt update
sudo apt install openssh-server
sudo systemctl enable ssh
sudo systemctl start ssh
```

On vérifie ensuite l'état du service avec `sudo systemctl status ssh` : le service est **enabled** (lancé au démarrage) et **active (running)**. Le journal montre aussi la connexion acceptée pour l'utilisateur kali depuis 192.168.1.246 (après une première tentative avec un mauvais mot de passe).

![État du service SSH et journal des connexions (serveur Kali, Maïmouna)](./media/image2.png)

*Figure 1 – État du service SSH et journal des connexions (serveur Kali, Maïmouna)*

![Démarrage et état du service SSH (serveur Ubuntu, Mouhamed)](./media/image3.png)

*Figure 2 – Démarrage et état du service SSH (serveur Ubuntu, Mouhamed)*

**Vérification que le port 22 est ouvert :** avec `sudo ss -tlnp | grep :22`, on voit que sshd écoute sur le port 22.

![Port 22 en écoute sur le serveur Kali (Maïmouna)](./media/image4.png)

*Figure 3 – Port 22 en écoute sur le serveur Kali (Maïmouna)*

![Port 22 en écoute sur le serveur Ubuntu (Mouhamed)](./media/image5.png)

*Figure 4 – Port 22 en écoute sur le serveur Ubuntu (Mouhamed)*

## 2. Connexion SSH depuis le client

Depuis le client Windows, on se connecte au serveur avec la commande ssh :

***Maïmouna (serveur 192.168.1.194) :***

```
ssh kali@192.168.1.194
```

![Connexion SSH au serveur Kali (Maïmouna)](./media/image6.png)

*Figure 5 – Connexion SSH au serveur Kali (Maïmouna)*

***Mouhamed (serveur 192.168.1.12) :***

```
ssh Mouhamed@192.168.1.12
```

![Connexion SSH au serveur Ubuntu (Mouhamed)](./media/image7.png)

*Figure 6 – Connexion SSH au serveur Ubuntu (Mouhamed)*

## 3. Configuration des clés SSH

**Génération de la paire de clés.** Nous avons gardé l'emplacement par défaut et nous n'avons pas mis de passphrase.

***Maïmouna : algorithme ed25519***

```
ssh-keygen -t ed25519
```

La clé privée est enregistrée dans `C:\Users\maimo\.ssh\id_ed25519` et la clé publique dans `id_ed25519.pub`.

![Génération de la paire de clés ed25519 (Maïmouna)](./media/image8.png)

*Figure 7 – Génération de la paire de clés ed25519 (Maïmouna)*

***Mouhamed : algorithme rsa***

```
ssh-keygen -t rsa
```

La clé privée est enregistrée dans `C:\Users\mouha\.ssh\id_rsa` et la clé publique dans `id_rsa.pub`.

![Génération de la paire de clés rsa (Mouhamed)](./media/image9.png)

*Figure 8 – Génération de la paire de clés rsa (Mouhamed)*

**Vérification de la présence des fichiers :** on liste le contenu du dossier `.ssh`.

![Contenu du dossier .ssh côté Maïmouna](./media/image10.png)

*Figure 9 – Contenu du dossier .ssh côté Maïmouna*

![Contenu du dossier .ssh côté Mouhamed](./media/image11.png)

*Figure 10 – Contenu du dossier .ssh côté Mouhamed*

### Copie de la clé publique sur le serveur (Maïmouna)

J'envoie la clé publique dans le fichier `~/.ssh/authorized_keys` de l'utilisateur kali sur le serveur 192.168.1.194. Le mot de passe est demandé une dernière fois à ce moment-là.

```
type $env:USERPROFILE\.ssh\id_ed25519.pub | ssh kali@192.168.1.194 "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"
```

**Test de connectivité.** Je me reconnecte en utilisant ma clé privée avec `ssh -i $env:USERPROFILE\.ssh\id_ed25519 kali@192.168.1.194`. Cette fois, **aucun mot de passe n'est demandé** et j'arrive directement sur le prompt kali@kali : l'authentification par clé fonctionne.

![Copie de la clé publique puis connexion par clé sans mot de passe (Maïmouna)](./media/image12.png)

*Figure 11 – Copie de la clé publique puis connexion par clé sans mot de passe (Maïmouna)*

### Copie de la clé publique sur le serveur (Mouhamed)

Étant déjà dans le dossier `~/.ssh`, j'exécute la commande de copie et la clé publique est copiée avec succès. Ensuite, je me connecte à l'aide de la clé et j'y arrive parfaitement sans avoir besoin de saisir le mot de passe.

![Copie de la clé publique et connexion par clé (Mouhamed)](./media/image13.png)

*Figure 12 – Copie de la clé publique et connexion par clé (Mouhamed)*

## 4. Tunnel SSH en ligne de commande

Le principe est de faire passer d'autres protocoles (HTTP, MySQL/MariaDB…) à l'intérieur d'une connexion SSH, donc à travers le port 22 qui est autorisé et chiffré.

### Partie Maïmouna : serveur web et base de données

J'ai testé avec un serveur web (Apache2) et une base de données (MariaDB) installés sur la machine Kali.

**Test avec le serveur web.** Le service Apache2 est bien **active (running)** sur le serveur :

![Service Apache2 actif sur le serveur Kali](./media/image14.png)

*Figure 13 – Service Apache2 actif sur le serveur Kali*

Depuis le client, je crée le tunnel : le port local 1024 est redirigé vers le port 80 du serveur.

```
ssh -L 1024:127.0.0.1:80 kali@192.168.1.194
```

![Création du tunnel SSH vers le port 80](./media/image15.png)

*Figure 14 – Création du tunnel SSH vers le port 80*

Je lance ensuite le navigateur sur le client et j'ouvre `http://localhost:1024` : la page « Apache2 Debian Default Page – It works! » du serveur s'affiche. Le trafic HTTP passe donc bien par le tunnel SSH.

![Page par défaut d&#39;Apache2 affichée à travers le tunnel](./media/image16.png)

*Figure 15 – Page par défaut d'Apache2 affichée à travers le tunnel*

**Test avec la base de données.** Sur le serveur, MariaDB (version 11.8.9) est **active (running)** et écoute en local sur le port 3306.

![Service MariaDB actif sur le serveur Kali](./media/image17.png)

*Figure 16 – Service MariaDB actif sur le serveur Kali*

Pour la base de données, je crée un tunnel qui redirige le port local 3307 du client vers le port 3306 du serveur :

```
ssh -L 3307:127.0.0.1:3306 kali@192.168.1.194
```

Sur le client, la commande `netstat -an | findstr 3307` montre que le port 3307 est bien en écoute (LISTENING) sur 127.0.0.1 et \[::1\], ce qui confirme que le tunnel est ouvert.

![Port 3307 en écoute sur le client](./media/image18.png)

*Figure 17 – Port 3307 en écoute sur le client*

Je me connecte ensuite à la base à travers le tunnel avec `mysql -h 127.0.0.1 -P 3307 -u testuser -p`. La connexion réussit (« Welcome to the MariaDB monitor », serveur 11.8.9-MariaDB). Dans la base tp_ssh, la requête `SELECT * FROM test;` renvoie la ligne « Tunnel SSH OK », et `SELECT @@hostname;` renvoie kali, ce qui prouve que je suis bien connectée à la base du serveur distant et non à une base locale.

![Connexion à MariaDB à travers le tunnel SSH](./media/image19.png)

*Figure 18 – Connexion à MariaDB à travers le tunnel SSH*

### Partie Mouhamed : serveur web Apache sur Ubuntu

Ayant utilisé la méthode du serveur web, j'ai d'abord commencé par installer Apache :

![Installation d&#39;Apache2 sur le serveur Ubuntu](./media/image20.png)

*Figure 19 – Installation d'Apache2 sur le serveur Ubuntu*

Par la suite, je l'ai activé puis vérifié son état actuel. On voit qu'il est bel et bien actif grâce au texte en vert **active (running)** : je peux donc passer à l'étape suivante.

![Démarrage et état du service Apache2](./media/image21.png)

*Figure 20 – Démarrage et état du service Apache2*

À présent, nous exécutons la commande suivante, qui permet de vérifier si Apache fonctionne réellement. Si c'est le cas, du code HTML s'affiche : c'est ce que nous avons obtenu, Apache fonctionne donc parfaitement.

```
curl http://127.0.0.1
```

![Réponse HTML d&#39;Apache en local](./media/image22.png)

*Figure 21 – Réponse HTML d'Apache en local*

Nous pouvons maintenant créer le tunnel SSH depuis Windows en exécutant :

```
ssh -L 1024:127.0.0.1:80 Mouhamed@192.168.1.12
```

![Création du tunnel SSH depuis Windows](./media/image23.png)

*Figure 22 – Création du tunnel SSH depuis Windows*

Le tunnel est actif. Pour savoir si nous accédons bien au serveur web d'Ubuntu depuis Windows à travers le tunnel, nous ouvrons un navigateur sur Windows et saisissons l'adresse suivante :

```
http://127.0.0.1:1024
```

Si la réponse du serveur Apache apparaît, cela signifie que nous avons réussi. Voici le résultat :

![Réponse du serveur Apache d&#39;Ubuntu à travers le tunnel](./media/image24.png)

*Figure 23 – Réponse du serveur Apache d'Ubuntu à travers le tunnel*

## Conclusion

Ce TP nous a permis d'installer et de vérifier un serveur SSH, de s'y connecter depuis un client Windows, de configurer l'authentification par clé (ed25519) pour se connecter sans mot de passe, et de créer des tunnels SSH pour accéder de façon sécurisée à un serveur web (port 1024) et à une base de données MariaDB (port 3307).

# TP 1 : Configuration et utilisation de RDP

## Partie 1 : Activer le Bureau à distance sur le serveur Windows

### 1.1 Vérification de la version de Windows

Le serveur tourne sous **Windows 11**, édition **Professionnel** (version 25H2). L'édition Home ne peut pas servir de serveur RDP.

![Informations sur l&#39;édition de Windows](./media/image25.png)

*Figure 24 – Informations sur l'édition de Windows*

### 1.2 Activation du Bureau à distance

Dans **Paramètres \> Système \> Bureau à distance**, j'ai activé l'option **Activer le Bureau à distance**. Le nom du PC est maimouna et son adresse IP 192.168.1.246.

![Bureau à distance activé dans les paramètres](./media/image26.png)

*Figure 25 – Bureau à distance activé dans les paramètres*

![Adresse IP du PC Windows (192.168.1.246)](./media/image27.png)

*Figure 26 – Adresse IP du PC Windows (192.168.1.246)*

### 1.3 Accès des utilisateurs

Par défaut, seuls les administrateurs peuvent se connecter. J'ai autorisé l'utilisateur « moussa » avec **Sélectionner les utilisateurs pouvant utiliser le Bureau à distance \> Ajouter**.

![Utilisateur autorisé à utiliser le Bureau à distance](./media/image28.png)

*Figure 27 – Utilisateur autorisé à utiliser le Bureau à distance*

### 1.4 Pare-feu

Dans le **Pare-feu Windows Defender avec sécurité avancée**, j'ai vérifié que les règles **Bureau à distance (TCP-In)** et **Bureau à distance (UDP-In)** sont activées.

![Règles du pare-feu pour le Bureau à distance](./media/image29.png)

*Figure 28 – Règles du pare-feu pour le Bureau à distance*

![Port 3389 en écoute sur le serveur](./media/image30.png)

*Figure 29 – Port 3389 en écoute sur le serveur*

## Partie 2 : Connexion depuis un client Windows

### 2.1 Ouverture de l'outil et saisie des informations

Sur le client, j'ai lancé **Connexion Bureau à distance** (mstsc), saisi l'adresse du serveur dans le champ **Ordinateur** puis cliqué sur **Se connecter**.

![Connexion Bureau à distance (mstsc)](./media/image31.png)

*Figure 30 – Connexion Bureau à distance (mstsc)*

### 2.2 Authentification

J'ai saisi le nom d'utilisateur et le mot de passe d'un compte autorisé sur le serveur.

![Saisie des identifiants](./media/image32.jpg)

*Figure 31 – Saisie des identifiants*

![Avertissement du certificat](./media/image33.jpg)

*Figure 32 – Avertissement du certificat*

### 2.3 Options de connexion

Dans **Afficher les options** : **Affichage** (résolution, profondeur de couleur), **Ressources locales** (son, presse-papiers, lecteurs locaux pour transférer des fichiers) et **Expérience** (qualité selon la bande passante). Pour ma connexion, dans l'onglet **Ressources locales**, les options **Imprimantes** et **Presse-papiers** sont cochées, et les combinaisons de touches Windows (comme ALT+TAB) s'appliquent **en mode plein écran uniquement**.

![Onglet Ressources locales](./media/image34.png)

*Figure 33 – Onglet Ressources locales*

### 2.4 Prise de contrôle à distance

Après la validation des identifiants, la connexion au serveur **192.168.1.246** est établie : la barre en haut de l'écran affiche l'adresse du serveur et l'écran de connexion du compte **moussa** apparaît. Windows 11 n'autorise qu'une seule session à la fois : il prévient donc qu'un autre utilisateur est déjà connecté sur le serveur et qu'il sera déconnecté si l'on continue.

![Session RDP ouverte](./media/image35.jpg)

*Figure 34 – Session RDP ouverte*

## Partie 3 : Connexion depuis un client Linux

### 3.1 Installation de Remmina

```
sudo apt update
sudo apt install remmina remmina-plugin-rdp
```

![Installation de Remmina](./media/image36.png)

*Figure 35 – Installation de Remmina*

### 3.2 Configuration de la connexion

Dans Remmina, **Nouvelle connexion** : protocole **RDP – Remote Desktop Protocol**, serveur **192.168.1.246** (l'adresse du PC Windows), nom d'utilisateur **moussa** et son mot de passe, puis **Enregistrer et se connecter**.

![Configuration de la connexion dans Remmina](./media/image37.png)

*Figure 36 – Configuration de la connexion dans Remmina*

### 3.3 Test de la connexion

Remmina signale que le certificat du serveur a changé ; son nom est **maimouna**, ce qui confirme qu'il s'agit bien du PC Windows. Je l'ai accepté avec **Yes**. La connexion s'établit : Windows affiche l'écran de connexion du compte **moussa** et prévient qu'un autre utilisateur est actuellement connecté sur le PC.

![Avertissement du certificat dans Remmina](./media/image38.png)

*Figure 37 – Avertissement du certificat dans Remmina*

![Session RDP ouverte depuis Remmina](./media/image39.png)

*Figure 38 – Session RDP ouverte depuis Remmina*

## Partie 4 : RDP sous VirtualBox

### 4.1 Activation du serveur RDP de la machine virtuelle

Dans VirtualBox, **Configuration de la VM \> Affichage \> Bureau à distance** : j'ai coché **Activer le serveur**, avec le port **3390** au lieu de 3389 : ce port est déjà utilisé par le Bureau à distance de Windows sur cette même machine.

![Serveur RDP de VirtualBox sur le port 3390](./media/image40.png)

*Figure 39 – Serveur RDP de VirtualBox sur le port 3390*

### 4.2 Adresse IP de la machine physique

Après avoir validé, j'ai démarré la VM. Pour se connecter, il suffit de l'adresse IP de la **machine physique**, qui est la même que celle utilisée dans la partie 1 : **192.168.1.246**.

### 4.3 Test depuis un client Windows

Avec **Connexion Bureau à distance**, j'ai saisi l'adresse IP de la machine physique suivie du port : `192.168.1.246:3390`. Windows affiche un avertissement de certificat : le nom indiqué est celui de la VM (kali-linux-2026.3-virtualbox-amd64), ce qui confirme que la connexion arrive bien à la VM. J'ai cliqué sur **Oui**. Le bureau de la VM s'affiche, et la commande `ip a` lancée dans un terminal de la VM montre l'adresse de la VM (192.168.1.194), différente de celle du PC (192.168.1.246).

![Avertissement du certificat de la VM](./media/image41.png)

*Figure 40 – Avertissement du certificat de la VM*

![Bureau de la VM Kali affiché en RDP](./media/image42.png)

*Figure 41 – Bureau de la VM Kali affiché en RDP*

# TP 2 : Configuration et utilisation de VNC

Dans ce TP, le **serveur VNC** est la machine virtuelle **Kali Linux** (adresse **192.168.1.194**) et la **machine cliente** est le PC Windows (adresse **192.168.1.246**). Le serveur utilise **TigerVNC** avec l'environnement de bureau **XFCE**.

## Partie 1 : Installation et configuration du serveur VNC

### 1.1 Mise à jour de la machine

Sur la machine serveur, j'ai mis le système à jour avec la commande suivante :

```
sudo apt update && sudo apt upgrade -y
```

*[Capture d'écran à insérer : mise à jour du système dans le terminal de la VM Kali]*

### 1.2 Installation du serveur VNC

TigerVNC était déjà installé sur la machine (version 1.16.2) ; la commande ci-dessous le confirme :

```
sudo apt install tigervnc-standalone-server -y
```

![TigerVNC déjà installé (version 1.16.2)](./media/image43.png)

*Figure 42 – TigerVNC déjà installé (version 1.16.2)*

### 1.3 Environnement de bureau

Kali Linux utilise déjà **XFCE** comme environnement de bureau. J'ai tout de même lancé la commande d'installation pour m'assurer que les paquets sont présents :

```
sudo apt install xfce4 xfce4-goodies -y
```

![Vérification de l&#39;installation de XFCE](./media/image44.png)

*Figure 43 – Vérification de l'installation de XFCE*

### 1.4 Initialisation du serveur VNC

J'ai démarré le serveur VNC pour créer la configuration initiale. La commande demande de définir le **mot de passe** de connexion. Le numéro de session **:1** correspond au port **5901** (5900 + 1).

```
vncserver :1
```

![Premier démarrage du serveur VNC](./media/image45.png)

*Figure 44 – Premier démarrage du serveur VNC*

### 1.5 Arrêt du serveur pour la configuration avancée

J'ai arrêté le serveur VNC pour pouvoir configurer les fichiers de démarrage :

```
vncserver -kill :1
```

![Arrêt de la session VNC :1](./media/image46.png)

*Figure 45 – Arrêt de la session VNC :1*

### 1.6 Personnalisation du fichier de configuration

J'ai ouvert le fichier `~/.config/tigervnc/xstartup` (avec TigerVNC 1.16, il se trouve dans ce dossier et non dans `~/.vnc`) pour indiquer l'environnement de bureau à lancer :

```
nano ~/.config/tigervnc/xstartup
```

Contenu du fichier (lancement de XFCE) :

```
#!/bin/bash
unset SESSION_MANAGER
unset DBUS_SESSION_BUS_ADDRESS
xrdb $HOME/.Xresources
exec dbus-launch --exit-with-session startxfce4
```

Les lignes `unset` et `dbus-launch` évitent un conflit avec la session XFCE déjà ouverte (message « Another session manager is already running »), et `exec` garde la session active : avec cette version de TigerVNC, la session s'arrête dès que le script se termine.

Puis j'ai rendu le script exécutable :

```
chmod +x ~/.config/tigervnc/xstartup
```

![Fichier xstartup et droits d&#39;exécution](./media/image47.png)

*Figure 46 – Fichier xstartup et droits d'exécution*

### 1.7 Relance du serveur VNC

J'ai relancé le serveur VNC pour appliquer la nouvelle configuration, puis j'ai vérifié qu'il écoute bien sur le port 5901. Cependant, par défaut, TigerVNC 1.16 n'accepte que les connexions locales (127.0.0.1) ; j'ai donc relancé le serveur avec l'option `-localhost no` pour autoriser la connexion depuis le PC Windows. La sortie de la commande `ss` passe alors de `127.0.0.1:5901` à `0.0.0.0:5901`.

```
vncserver :1
sudo ss -tlnp | grep 5901
vncserver -kill :1
vncserver -localhost no :1
sudo ss -tlnp | grep 5901
```

![Serveur VNC en écoute sur 127.0.0.1:5901 uniquement](./media/image48.png)

*Figure 47 – Serveur VNC en écoute sur 127.0.0.1:5901 uniquement*

![Serveur VNC en écoute sur 0.0.0.0:5901](./media/image49.png)

*Figure 48 – Serveur VNC en écoute sur 0.0.0.0:5901*

## Partie 2 : Connexion depuis une machine cliente

### 2.1 Installation du client VNC

Sur le PC Windows, j'ai téléchargé et installé le client **TigerVNC Viewer**.

![Installation de TigerVNC Viewer](./media/image50.png)

*Figure 49 – Installation de TigerVNC Viewer*

### 2.2 Connexion au serveur VNC

J'ai ouvert le client et saisi l'adresse du serveur suivie du numéro de session : `192.168.1.194:1` (équivalent à `192.168.1.194:5901`). J'ai ensuite saisi le **mot de passe** défini lors de la configuration initiale du serveur.

![Saisie de l&#39;adresse du serveur dans TigerVNC Viewer](./media/image51.png)

*Figure 50 – Saisie de l'adresse du serveur dans TigerVNC Viewer*

![Authentification VNC](./media/image52.png)

*Figure 51 – Authentification VNC*

### 2.3 Test de la connexion

Une fois connecté, le **bureau XFCE** du serveur s'affiche sur l'écran du client. J'ai testé les interactions : ouverture du gestionnaire de fichiers, accès aux paramètres et lancement d'un terminal, ce qui confirme que le VNC fonctionne correctement.

![Bureau XFCE du serveur affiché sur le client](./media/image53.png)

*Figure 52 – Bureau XFCE du serveur affiché sur le client*

## Partie 3 : Sécurisation de la connexion VNC avec un tunnel SSH

### 3.1 Configuration du tunnel SSH

Le trafic VNC n'est pas chiffré par défaut : je l'ai donc fait passer dans un **tunnel SSH**. Sur le serveur, j'ai d'abord activé le service SSH :

```
sudo systemctl enable --now ssh
```

Puis, sur le PC Windows, j'ai ouvert un terminal (PowerShell) et créé le tunnel avec la commande suivante, où **kali** est l'utilisateur de la VM et **192.168.1.194** son adresse IP :

```
ssh -L 5901:localhost:5901 kali@192.168.1.194
```

Cette commande relie le port **5901 du client** au port **5901 du serveur** à travers SSH, ce qui chiffre le trafic VNC. Le terminal doit rester ouvert tant que le tunnel est utilisé.

![Création du tunnel SSH pour VNC](./media/image54.png)

*Figure 53 – Création du tunnel SSH pour VNC*

### 3.2 Connexion au serveur VNC via le tunnel

Dans le client VNC, je me suis connecté à `localhost:5901` au lieu de l'adresse du serveur. Le client envoie alors son trafic dans le tunnel SSH, qui le transmet au serveur de façon chiffrée.

![Connexion VNC à localhost:5901](./media/image55.png)

*Figure 54 – Connexion VNC à localhost:5901*

### 3.3 Vérification du chiffrement

Sur le serveur, j'ai consulté les journaux SSH : ils montrent la connexion du client (192.168.1.246) acceptée par SSH, ce qui confirme que la session VNC passe bien par le tunnel.

```
sudo journalctl -u ssh --no-pager | tail -n 10
```

![Journaux SSH du serveur](./media/image56.png)

*Figure 55 – Journaux SSH du serveur*

# TP : Mise en place d'un accès noVNC pour le contrôle à distance via un navigateur web

Ce TP permet de contrôler le serveur VNC (la VM Kali, **192.168.1.194**) depuis un simple **navigateur web**, sans installer de logiciel client, grâce à **noVNC** et à **websockify**.

## Étape 1 : Installation du serveur VNC et de noVNC

### 1.1 Mise à jour du système

La mise à jour du système a déjà été effectuée au début du TP 2 (`sudo apt update && sudo apt upgrade -y`) ; je ne l'ai donc pas refaite ici.

### 1.2 Installation du serveur VNC

**TigerVNC** était déjà installé lors du TP précédent ; la commande ci-dessous le confirme :

```
sudo apt install tigervnc-standalone-server -y
```

![TigerVNC déjà installé](./media/image57.png)

*Figure 56 – TigerVNC déjà installé*

### 1.3 Installation de noVNC

**git** était déjà installé, et le dépôt noVNC avait déjà été cloné dans le dossier `/opt/` : la commande `git clone` indique donc que le dossier existe déjà. Voici les commandes exécutées :

```
sudo apt install git -y
cd /opt
sudo git clone https://github.com/novnc/noVNC.git
cd /opt/noVNC
```

![Installation de git et dépôt noVNC](./media/image58.png)

*Figure 57 – Installation de git et dépôt noVNC*

### 1.4 Installation de Websockify

**Websockify** est nécessaire pour servir noVNC. Il était déjà installé (version 0.13.0) : la commande pip le confirme. Sur Kali, pip protège les paquets du système, j'ai donc ajouté l'option `--break-system-packages`.

```
sudo apt install python3-pip -y
sudo pip3 install websockify --break-system-packages
```

![Websockify déjà installé (version 0.13.0)](./media/image59.png)

*Figure 58 – Websockify déjà installé (version 0.13.0)*

## Étape 2 : Configuration du serveur VNC

### 2.1 Session VNC

La session VNC a été configurée dans le TP 2 : le **mot de passe VNC** est déjà défini et la session **:1** correspond au port **5901**.

### 2.2 Fichier xstartup

Avec TigerVNC 1.16, le fichier de démarrage se trouve dans `~/.config/tigervnc/xstartup` (et non dans `~/.vnc`). Je l'ai ouvert avec nano pour indiquer l'environnement de bureau à lancer :

```
nano ~/.config/tigervnc/xstartup
```

Contenu du fichier (lancement de XFCE) :

```
#!/bin/bash
unset SESSION_MANAGER
unset DBUS_SESSION_BUS_ADDRESS
xrdb $HOME/.Xresources
exec dbus-launch --exit-with-session startxfce4
```

Les lignes `unset` et `dbus-launch` évitent un conflit avec la session XFCE déjà ouverte (message « Another session manager is already running »), et `exec` garde la session active : avec cette version de TigerVNC, la session s'arrête dès que le script se termine.

Puis j'ai rendu le fichier exécutable :

```
chmod +x ~/.config/tigervnc/xstartup
```

![Fichier xstartup rendu exécutable](./media/image60.png)

*Figure 59 – Fichier xstartup rendu exécutable*

### 2.3 Redémarrage de la session VNC

J'ai vérifié le contenu du fichier, puis redémarré le serveur VNC pour appliquer les modifications :

```
cat ~/.config/tigervnc/xstartup
vncserver -kill :1
vncserver :1
```

![Redémarrage de la session VNC](./media/image61.png)

*Figure 60 – Redémarrage de la session VNC*

## Étape 3 : Lancer noVNC et configurer le service web

### 3.1 Lancer Websockify

Websockify établit la liaison entre le serveur VNC et le navigateur. Je l'ai lancé avec le script fourni par noVNC :

```
cd /opt/noVNC
./utils/novnc_proxy --vnc localhost:5901
```

Ici, `localhost:5901` est le port du serveur VNC. Le script affiche l'adresse à ouvrir dans le navigateur ; noVNC écoute sur le port **6080**.

![Lancement de novnc_proxy](./media/image62.png)

*Figure 61 – Lancement de novnc_proxy*

### 3.2 Accès à noVNC via le navigateur

Sur le PC Windows, j'ai ouvert un navigateur et saisi l'adresse suivante, puis cliqué sur **Connect** et saisi le mot de passe VNC :

```
http://192.168.1.194:6080/vnc.html
```

![Page de connexion noVNC](./media/image63.png)

*Figure 62 – Page de connexion noVNC*

![Bureau du serveur affiché dans le navigateur](./media/image64.png)

*Figure 63 – Bureau du serveur affiché dans le navigateur*

## Étape 4 : Sécurisation de la connexion avec un tunnel SSH (optionnel)

Pour chiffrer la connexion, j'ai créé un tunnel SSH entre le client et le serveur. Sur le PC Windows (PowerShell) :

```
ssh -L 6080:localhost:6080 kali@192.168.1.194
```

J'ai ensuite accédé à noVNC dans le navigateur avec l'adresse suivante. Le tunnel redirige la connexion à travers SSH et chiffre les données échangées.

```
http://localhost:6080/vnc.html
```

![Accès à noVNC à travers le tunnel SSH](./media/image65.png)

*Figure 64 – Accès à noVNC à travers le tunnel SSH*

## Étape 5 : Tests et vérification

### 5.1 Connexion VNC

Depuis le navigateur, je me suis connecté au serveur noVNC et j'ai testé les fonctionnalités : souris, clavier, ouverture du gestionnaire de fichiers et d'un terminal.

![Tests des fonctionnalités depuis le navigateur](./media/image66.png)

*Figure 65 – Tests des fonctionnalités depuis le navigateur*

### 5.2 Stabilité du service

J'ai redémarré la machine pour vérifier si VNC et noVNC démarrent automatiquement. **Ils ne redémarrent pas tout seuls** : le serveur VNC et noVNC ont été lancés à la main (`vncserver :1` et `novnc_proxy`). Après un redémarrage, il faut donc les relancer, ou bien les déclarer comme services **systemd** pour un démarrage automatique.

![Vérification après redémarrage de la machine](./media/image67.png)

*Figure 66 – Vérification après redémarrage de la machine*

### 5.3 Questions de réflexion

***Quelle est l'utilité de Websockify dans l'architecture de noVNC ?***

Le client noVNC est une page web (HTML5 et JavaScript), et un navigateur ne peut pas ouvrir de connexion TCP brute. Or un serveur VNC parle le protocole RFB sur TCP (port 5901). **Websockify** sert de passerelle : il reçoit les connexions **WebSocket** du navigateur et les convertit en connexions **TCP** vers le serveur VNC, et inversement. Sans lui, le navigateur ne peut pas communiquer avec le serveur VNC. Le script `novnc_proxy` sert aussi les fichiers de la page noVNC.

***Quelles sont les différences entre noVNC et les autres clients VNC standards ?***

Un client VNC standard (TigerVNC Viewer, RealVNC, Remmina) est une **application à installer** qui se connecte directement au serveur en TCP sur le port 5900 + n. noVNC est un client **dans le navigateur** : rien à installer, il fonctionne sur tout appareil doté d'un navigateur, mais il passe par **websockify** et par un port web (6080).

***Quels sont les avantages et inconvénients de noVNC par rapport à une application VNC native ?***

**Avantages :** aucune installation côté client, utilisable sur tous les systèmes (Windows, Linux, macOS, mobile), accès simple par une adresse web, passe plus facilement les pare-feux (port HTTP) et peut être placé derrière un serveur HTTPS.

**Inconvénients :** performances un peu moins bonnes (latence, compression), moins de fonctionnalités (presse-papiers, raccourcis clavier et transfert de fichiers limités par le navigateur), un composant supplémentaire à installer et à surveiller (websockify), et un trafic non chiffré en HTTP si on ne le protège pas par un tunnel SSH ou HTTPS.
