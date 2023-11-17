# Présupposition

Les présuppositions suivantes seront faites ici mais elles peuvent être contournées.

**Le serveur utilise `debian` comme système d'exploitation**. Une autre distribution linux peut-être utilisée facilement en modifiant légèrement les commandes systèmes utilisées. Il sera en revanche surement plus complexe de réaliser l'installation sous MacOS ou Windows.
EMC2 n'a pas été testée sous ces autres systèmes d'exploitations.

**Nous utilisons PHP-FPM et Apache sur les instances de l'Université de Caen Normandie**. Il est surement possible d'en utiliser ici d'autres en adaptant les configurations qui seront décrites dans la suite.

**Nous supposerons aussi que si le serveur est derrière un proxy alors les variables d'environnement associées sont bien positionnées**. Notamment les variables `http_proxy` et `https_proxy`.

**Nous supposerons que EMC2 sera installée dans le répertoire `/var/www/html` du serveur**. Ceci est facilement contournable en modifiant les configuration du serveur web.

# Installation de PHP8, des modules/extensions utiles et autres choses utiles

L'installation de PHP8 et des modules/extensions se fait directement avec le gestionnaire de paquet de la distribution utilisée ; dans le cas de `debian` il s'agit de `apt`.

```bash
user@serveur:/var/www/html$ apt install php-fpm
user@serveur:/var/www/html$ apt install php8.2-bcmath php8.2-intl php8.2-ldap php8.2-xml php8.2-mbstring php8.2-gd php8.2-curl php8.2-pgsql
```
On aura besoin de git pour la récupération du dépôt et les futures mises à jour

```bash
user@serveur:~$ apt install git
```

On aura besoin de composer pour la récupération des bibliothèques php

```bash
user@serveur:~$ apt install composer
user@serveur:~$ composer self-update --2.2
```

# Récupération du dépôt et des bibliothèques associées

La prochaine étape consiste à cloner le dépôt.

```bash
user@serveur:~$ cd /var/www
user@serveur:/var/www$ git clone https://github.com/EsupPortail/esup-emc2.git
user@serveur:/var/www$ mv esup-emc2 html
```

Le fichier `composer.json` contient la liste des bibliothèques nécessaire à EMC2.
Elle s'installe grace à `composer`.

```bash
user@serveur:/var/www$ cd html
user@serveur:/var/www/html$ composer install
```

# Récupération et configuration

BDD
MAIL

