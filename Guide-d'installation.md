# Présupposition

Les présupposition suivante seront faite ici mais elles peuvent être contournées.

**Le serveur utilise `debian` comme système d'exploitation**. Une autre distribution linux peut-être utilisée facilement en modifiant légèrement les commandes systèmes utilisées. Il sera en revanche surement plus complexe de réaliser l'installation sous MacOS ou Windows.
EMC2 n'a pas été testé sous ces autres systèmes d'exploitations.

**Nous utilisons PHP-FPM et Apache sur les instances de l'Université de Caen Normandie**. Il est surement possible d'utiliser ici d'autres choses en adaptant les configurations qui seront décrites dans la suite.

**Nous supposerons aussi que si le serveur est derrière un proxy alors les variables d'environnement associées sont bien positionnées**. Notamment les variables `http_proxy` et `https_proxy`.

**Nous supposerons que EMC2 sera installé dans le répertoire `/var/www/html` du serveur**. Ceci est facilement contournable en modifiant les configuration du serveur web.

# Installation de PHP8 et des modules/extensions utiles

L'installation de PHP8 et des modules/extensions se fait directement avec le gestionnaire de paquet de la distribution utilisée ; dans le cas de `debian` il s'agit de `apt`.

```bash
apt install php8.0-fpm

apt install php8.0-bcmath php8.0-intl php8.0-ldap php8.0-xml php8.0-mbstring php8.0-gd php8.0-curl php8.0-pgsql
```
