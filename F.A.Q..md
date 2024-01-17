* **Quelle version de PHP ai-je besoin ?**

Aujourd'hui EMC2 fonctionne en `PHP 8.2` (Security Support Until Dec 2025).

***

* **Quelle liste des modules/extensions ai-je besoin ?**

Voici la liste des modules/extensions lister par la commande `dpkg -l | grep php` : 
`php-common` (Common files for PHP packages),
`php-pear` (PEAR Base System),
`php8.2-bcmath` (Bcmath module for PHP),
`php8.2-cli` (command-line interpreter for the PHP scripting language),
`php8.2-common` (documentation, examples and common module for PHP),
`php8.2-curl` (CURL module for PHP),
`php8.2-dev` (Files for PHP8.2 module development),
`php8.2-fpm` (server-side, HTML-embedded scripting language (FPM-CGI binary)),
`php8.2-gd` (GD module for PHP),
`php8.2-intl` (Internationalisation module for PHP),
`php8.2-ldap` (LDAP module for PHP),
`php8.2-mbstring` (MBSTRING module for PHP),
`php8.2-opcache` (Zend OpCache module for PHP),
`php8.2-pgsql` (PostgreSQL module for PHP),
`php8.2-readline` (readline module for PHP),
`php8.2-xml` (DOM, SimpleXML, XML, and XSL module for PHP).

***

* **Dois-je installer `Laminas` ?**

L'installation de EMC2 se chargera d'installer Laminas.

***

* **Quelle version de PostGreSQL utilisée ? Quelles extensions sont nécessaires ?**

EMC2 n'utilise pas de chose particulière et devrait pouvoir fonctionner sur les instances récentes de PostGreSQL. 
Pour repère à UCN la version utilisée est la version 13.

L'extension `unaccent` est nécessaire pour permettre les recherches parmi les agents de l'établissement.