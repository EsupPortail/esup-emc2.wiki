* **Quelle version de PHP ai-je besoin ?**

Aujourd'hui EMC2 fonctionne en `PHP 8.0` (Security Support Until 26 Nov 2023).
Mais passera prochaine en `PHP 8.2` ; il reste quelques ajustements autour des bibliothèques "unicaen" utilisées dans le projet.

***

* **Quelle liste des modules/extensions ai-je besoin ?**

Voici la liste des modules/extensions lister par la commande `dpkg -l | grep php` : 
`php-common` (Common files for PHP packages),
`php-pear` (PEAR Base System),
`php8.0-bcmath` (Bcmath module for PHP),
`php8.0-cli` (command-line interpreter for the PHP scripting language),
`php8.0-common` (documentation, examples and common module for PHP),
`php8.0-curl` (CURL module for PHP),
`php8.0-dev` (Files for PHP8.0 module development),
`php8.0-fpm` (server-side, HTML-embedded scripting language (FPM-CGI binary)),
`php8.0-gd` (GD module for PHP),
`php8.0-intl` (Internationalisation module for PHP),
`php8.0-ldap` (LDAP module for PHP),
`php8.0-mbstring` (MBSTRING module for PHP),
`php8.0-opcache` (Zend OpCache module for PHP),
`php8.0-pgsql` (PostgreSQL module for PHP),
`php8.0-readline` (readline module for PHP),
`php8.0-xml` (DOM, SimpleXML, XML, and XSL module for PHP).

***

* **Dois-je installer `Laminas` ?**

L'installation de EMC2 se chargera d'installer Laminas.

***

* **Quelle version de PostGreSQL utilisée ?**

EMC2 n'utilise pas de chose particulière et devrai pouvoir fonctionner sur les instances récentes de PostGreSQL. 
Pour repère à UCN la version utilisé est la version 13.