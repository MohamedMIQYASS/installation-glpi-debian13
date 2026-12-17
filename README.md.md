# Installation de GLPI sur Debian 13

> Documentation réalisée dans le cadre d'un projet de BTS SIO – option SISR.  
> Procédure basée sur une installation de GLPI sur Debian 13 avec Apache2, PHP et MariaDB.

## Sommaire

- [1. Présentation](#1-présentation)
- [2. Architecture et prérequis](#2-architecture-et-prérequis)
- [3. Mise à jour du système](#3-mise-à-jour-du-système)
- [4. Installation d'Apache2](#4-installation-dapache2)
- [5. Installation de PHP et des extensions](#5-installation-de-php-et-des-extensions)
- [6. Installation et sécurisation de MariaDB](#6-installation-et-sécurisation-de-mariadb)
- [7. Création de la base de données GLPI](#7-création-de-la-base-de-données-glpi)
- [8. Téléchargement et installation de GLPI](#8-téléchargement-et-installation-de-glpi)
- [9. Configuration d'Apache2](#9-configuration-dapache2)
- [10. Finalisation depuis l'interface Web](#10-finalisation-depuis-linterface-web)
- [11. Vérifications après installation](#11-vérifications-après-installation)
- [12. Sécurité et bonnes pratiques](#12-sécurité-et-bonnes-pratiques)
- [13. Dépannage](#13-dépannage)
- [14. Ressources](#14-ressources)

---

## 1. Présentation

**GLPI** (*Gestionnaire Libre de Parc Informatique*) est une solution web open source de gestion des services informatiques. Elle permet notamment de gérer un parc informatique, les demandes d'assistance et les incidents au moyen d'un système de tickets.

Dans le contexte du projet, GLPI centralise les demandes des utilisateurs afin de :

- éviter la perte ou le doublon de demandes ;
- faciliter la priorisation des incidents ;
- permettre aux utilisateurs de suivre leurs tickets ;
- donner aux techniciens un historique des interventions ;
- fournir une meilleure visibilité sur l'activité du support.

## 2. Architecture et prérequis

### Environnement utilisé

| Élément | Rôle |
|---|---|
| Debian 13 | Système d'exploitation du serveur |
| Apache2 | Serveur Web |
| PHP | Langage et environnement d'exécution de GLPI |
| MariaDB | Serveur de base de données |
| GLPI | Application de gestion du parc et du support |

### Informations à adapter

Avant de commencer, relever les informations de son environnement :

| Paramètre | Exemple / valeur à renseigner |
|---|---|
| Adresse IP du serveur | `192.168.1.50` |
| Nom DNS (facultatif) | `glpi.exemple.lan` |
| Nom de la base | `glpi` |
| Utilisateur SQL | `glpi` |
| Mot de passe SQL | À définir dans un gestionnaire de mots de passe |
| Version de GLPI | Version stable compatible avec l'environnement |

> **Important :** les adresses IP, noms et mots de passe de cette documentation sont des exemples. Remplacez-les par les valeurs de votre laboratoire. N'utilisez jamais le mot de passe d'exemple dans un environnement réel.

### Prérequis

- Une machine Debian 13 installée et accessible.
- Un accès Internet pour télécharger les paquets et GLPI.
- Un compte disposant des droits `root` ou `sudo`.
- Une adresse IP configurée sur le serveur.
- Un navigateur Web depuis un poste client.

Les versions de PHP et les extensions nécessaires dépendent de la version de GLPI choisie. Vérifiez les prérequis de la version dans la documentation officielle avant l'installation.

## 3. Mise à jour du système

Ouvrir un terminal sur le serveur Debian puis mettre à jour la liste des paquets et installer les mises à jour disponibles :

```bash
apt update
apt upgrade -y
```

## 4. Installation d'Apache2

Installer le serveur Web Apache :

```bash
apt install apache2 -y
```

Activer le service au démarrage et le démarrer :

```bash
systemctl enable --now apache2
```

Vérifier son état :

```bash
systemctl status apache2
```

Depuis un poste client, ouvrir un navigateur et saisir l'adresse IP du serveur :

```text
http://ADRESSE_IP_DU_SERVEUR
```

La page par défaut d'Apache doit s'afficher si le service est accessible.

## 5. Installation de PHP et des extensions

Installer PHP, le module permettant son utilisation avec Apache et les extensions couramment nécessaires à GLPI :

```bash
apt install php libapache2-mod-php php-cli php-common \
php-apcu php-bcmath php-bz2 php-curl php-gd php-intl \
php-ldap php-mbstring php-mysql php-xml php-zip -y
```

> La liste exacte des extensions dépend de la version de GLPI. Consultez les prérequis officiels et ajoutez ou retirez les extensions en conséquence.

Vérifier la version de PHP :

```bash
php -v
```

Vérifier les extensions chargées :

```bash
php -m
```

Redémarrer Apache pour prendre en compte la configuration PHP :

```bash
systemctl restart apache2
```

## 6. Installation et sécurisation de MariaDB

### 6.1 Installer MariaDB

Installer le serveur de base de données :

```bash
apt install mariadb-server -y
```

Activer et démarrer le service :

```bash
systemctl enable --now mariadb
```

Vérifier son état :

```bash
systemctl status mariadb
```

### 6.2 Sécuriser MariaDB

Lancer le script de sécurisation :

```bash
mariadb-secure-installation
```

Répondre aux questions proposées en fonction de la configuration souhaitée. En particulier, il est recommandé de :

- supprimer les comptes anonymes ;
- interdire la connexion distante du compte administrateur SQL ;
- supprimer la base de test ;
- recharger les privilèges.

Le mode d'authentification du compte `root` MariaDB peut dépendre de la configuration Debian. Suivre les indications du script et ne pas modifier inutilement un mécanisme d'authentification déjà sécurisé.

## 7. Création de la base de données GLPI

Ouvrir une session MariaDB avec les droits administrateur :

```bash
mariadb
```

Créer une base de données en UTF-8 :

```sql
CREATE DATABASE glpi
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_unicode_ci;
```

Créer un utilisateur dédié à GLPI. Remplacer `MOT_DE_PASSE_FORT` par un mot de passe unique et robuste :

```sql
CREATE USER 'glpi'@'localhost'
  IDENTIFIED BY 'MOT_DE_PASSE_FORT';
```

Accorder à cet utilisateur les droits sur la base GLPI :

```sql
GRANT ALL PRIVILEGES ON glpi.* TO 'glpi'@'localhost';
FLUSH PRIVILEGES;
```

Quitter MariaDB :

```sql
EXIT;
```

> Le compte SQL `glpi` est réservé à l'application. Il ne faut pas utiliser le compte administrateur `root` de MariaDB dans l'assistant d'installation de GLPI.

## 8. Téléchargement et installation de GLPI

### 8.1 Télécharger l'archive

Consulter la page officielle des versions de GLPI :

[https://github.com/glpi-project/glpi/releases](https://github.com/glpi-project/glpi/releases)

Télécharger une **version stable** compatible avec les versions de Debian, PHP et MariaDB installées. Éviter les versions de prépublication (*alpha*, *beta* ou *release candidate*) pour une installation destinée à être utilisée durablement.

Exemple de téléchargement avec `wget` (remplacer l'URL par celle de l'archive `.tgz` de la version stable choisie) :

```bash
cd /tmp
wget "URL_DE_L_ARCHIVE_GLPI.tgz"
```

### 8.2 Décompresser l'archive

```bash
tar -xzf glpi-*.tgz
```

Le dossier `glpi` est extrait dans le répertoire courant.

### 8.3 Déplacer les fichiers dans le répertoire Web

Déplacer le dossier GLPI dans `/var/www/` :

```bash
mv glpi /var/www/glpi
```

Vérifier que les fichiers sont présents :

```bash
ls -la /var/www/glpi
```

### 8.4 Configurer les permissions

Attribuer les fichiers au compte utilisé par Apache sur Debian :

```bash
chown -R www-data:www-data /var/www/glpi
```

> Cette commande attribue la propriété à Apache. En production, appliquez les permissions minimales nécessaires et suivez les recommandations de sécurité de la documentation GLPI pour les répertoires de données et de configuration.

## 9. Configuration d'Apache2

### 9.1 Créer un hôte virtuel

Créer le fichier de configuration :

```bash
nano /etc/apache2/sites-available/glpi.conf
```

Ajouter le contenu suivant. Adapter `ServerName` à l'adresse IP ou au nom DNS du serveur :

```apache
<VirtualHost *:80>
    ServerName glpi.exemple.lan

    DocumentRoot /var/www/glpi/public

    <Directory /var/www/glpi/public>
        Require all granted
        AllowOverride All
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/glpi_error.log
    CustomLog ${APACHE_LOG_DIR}/glpi_access.log combined
</VirtualHost>
```

Enregistrer le fichier et quitter l'éditeur.

> Le répertoire public de GLPI est utilisé comme racine Web. Il ne faut pas exposer directement l'ensemble du dossier de l'application.

### 9.2 Activer le site GLPI

```bash
a2ensite glpi.conf
```

### 9.3 Activer le module de réécriture

```bash
a2enmod rewrite
```

### 9.4 Désactiver le site par défaut d'Apache (facultatif)

Si ce serveur est dédié à GLPI :

```bash
a2dissite 000-default.conf
```

### 9.5 Vérifier et recharger Apache

Vérifier la syntaxe de la configuration :

```bash
apache2ctl configtest
```

Le résultat attendu est :

```text
Syntax OK
```

Recharger Apache :

```bash
systemctl reload apache2
```

Si nécessaire, redémarrer le service :

```bash
systemctl restart apache2
```

## 10. Finalisation depuis l'interface Web

Depuis un poste client, ouvrir un navigateur et accéder à :

```text
http://ADRESSE_IP_DU_SERVEUR
```

Si un nom DNS a été configuré, utiliser plutôt :

```text
http://glpi.exemple.lan
```

Suivre l'assistant d'installation :

1. Choisir la langue.
2. Accepter les conditions de licence.
3. Sélectionner l'installation.
4. Vérifier les prérequis et les extensions PHP. Corriger les éventuels avertissements bloquants.
5. Renseigner les paramètres de connexion à MariaDB :
   - serveur SQL : `localhost` ;
   - utilisateur SQL : `glpi` ;
   - mot de passe SQL : celui défini à l'étape 7.
6. Sélectionner la base de données `glpi`.
7. Laisser l'assistant initialiser la base.
8. Terminer l'installation et se connecter.

Les identifiants initiaux peuvent être affichés par l'assistant ou indiqués dans la documentation correspondant à la version installée. **Changer immédiatement les mots de passe des comptes par défaut** et supprimer ou désactiver les comptes de démonstration inutiles.

## 11. Vérifications après installation

Effectuer les contrôles suivants :

| Vérification | Résultat attendu |
|---|---|
| Accès HTTP au serveur | La page GLPI s'affiche |
| Service Apache | Actif |
| Service MariaDB | Actif |
| Connexion à la base | Réussie |
| Extensions PHP | Toutes les extensions requises sont présentes |
| Connexion à GLPI | Authentification fonctionnelle |
| Tableau de bord | Accessible après connexion |

Commandes utiles :

```bash
systemctl status apache2
systemctl status mariadb
apache2ctl configtest
php -v
php -m
```

### Captures d'écran à ajouter

Pour illustrer la procédure dans le dépôt GitHub, placer les captures dans un dossier `images/`, puis remplacer les noms ci-dessous par ceux de vos fichiers :

```text
images/
├── 01-installation-apache.png
├── 02-installation-php.png
├── 03-installation-mariadb.png
├── 04-creation-base-glpi.png
├── 05-configuration-apache.png
├── 06-assistant-installation.png
└── 07-tableau-de-bord-glpi.png
```

Exemple d'insertion dans ce README :

```markdown
![Tableau de bord GLPI](images/07-tableau-de-bord-glpi.png)
```

## 12. Sécurité et bonnes pratiques

- Utiliser une version stable de GLPI et maintenir l'application à jour.
- Utiliser HTTPS avec un certificat adapté, notamment en dehors d'un laboratoire isolé.
- Choisir des mots de passe robustes et uniques.
- Ne pas utiliser le compte SQL `root` pour l'application.
- Limiter l'exposition réseau du serveur et filtrer les accès avec un pare-feu.
- Sauvegarder régulièrement la base MariaDB et les fichiers nécessaires à GLPI.
- Tester les restaurations de sauvegarde.
- Ne jamais publier de mots de passe, de clés privées, de fichiers de configuration sensibles ou de données personnelles sur GitHub.
- Ne pas publier sur un dépôt public les adresses IP, noms d'hôtes ou informations internes d'une véritable organisation.

## 13. Dépannage

### La page GLPI ne s'affiche pas

Vérifier qu'Apache fonctionne :

```bash
systemctl status apache2
```

Consulter les journaux :

```bash
tail -n 50 /var/log/apache2/glpi_error.log
tail -n 50 /var/log/apache2/error.log
```

Vérifier également l'adresse IP, la connectivité réseau et les règles du pare-feu.

### Erreur de connexion à MariaDB

Vérifier le service :

```bash
systemctl status mariadb
```

Contrôler les informations saisies dans l'assistant GLPI : serveur, nom de la base, utilisateur et mot de passe.

Tester la connexion avec le compte GLPI :

```bash
mariadb -u glpi -p -h localhost glpi
```

### Une extension PHP est manquante

Afficher les extensions chargées :

```bash
php -m
```

Installer l'extension manquante en utilisant le nom du paquet Debian correspondant, puis redémarrer Apache :

```bash
apt install NOM_DU_PAQUET -y
systemctl restart apache2
```

### Erreur de permissions

Vérifier le propriétaire des fichiers :

```bash
ls -ld /var/www/glpi
```

Vérifier les journaux Apache et appliquer uniquement les permissions nécessaires. Éviter de donner des droits en écriture à tous les utilisateurs avec `chmod 777`.

## 14. Ressources

- [Site officiel de GLPI](https://glpi-project.org/)
- [Documentation officielle de GLPI](https://glpi-install.readthedocs.io/)
- [Versions et téléchargements GLPI sur GitHub](https://github.com/glpi-project/glpi/releases)
- [Documentation Debian](https://www.debian.org/doc/)
- [Documentation Apache HTTP Server](https://httpd.apache.org/docs/)
- [Documentation PHP](https://www.php.net/docs.php)
- [Documentation MariaDB](https://mariadb.com/kb/en/documentation/)

---

## Informations sur le projet

- **Formation :** BTS SIO – option SISR
- **Projet :** Mise en place d'une solution de gestion des incidents avec GLPI
- **Système :** Debian 13
- **Services :** Apache2, PHP et MariaDB
- **Auteur(s) :** À compléter
- **Date :** À compléter

