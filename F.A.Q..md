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
* ii  php8.0-dev                           1:8.0.30-2+0~20230904.59+debian11~1.gbp806e95                              amd64        Files for PHP8.0 module development
* ii  php8.0-fpm                           1:8.0.30-2+0~20230904.59+debian11~1.gbp806e95                              amd64        server-side, HTML-embedded scripting language (FPM-CGI binary)
* ii  php8.0-gd                            1:8.0.30-2+0~20230904.59+debian11~1.gbp806e95                              amd64        GD module for PHP
* ii  php8.0-intl                          1:8.0.30-2+0~20230904.59+debian11~1.gbp806e95                              amd64        Internationalisation module for PHP
* ii  php8.0-ldap                          1:8.0.30-2+0~20230904.59+debian11~1.gbp806e95                              amd64        LDAP module for PHP
* ii  php8.0-mbstring                      1:8.0.30-2+0~20230904.59+debian11~1.gbp806e95                              amd64        MBSTRING module for PHP
* ii  php8.0-opcache                       1:8.0.30-2+0~20230904.59+debian11~1.gbp806e95                              amd64        Zend OpCache module for PHP
* ii  php8.0-pgsql                         1:8.0.30-2+0~20230904.59+debian11~1.gbp806e95                              amd64        PostgreSQL module for PHP
* ii  php8.0-readline                      1:8.0.30-2+0~20230904.59+debian11~1.gbp806e95                              amd64        readline module for PHP
* ii  php8.0-xml                           1:8.0.30-2+0~20230904.59+debian11~1.gbp806e95                              amd64        DOM, SimpleXML, XML, and XSL module for PHP

***

* **Dois-je installer `Laminas` ?**

L'installation de EMC2 se chargera d'installer Laminas.

***

* **Quelle version de PostGreSQL utilisée ?**

EMC2 n'utilise pas de chose particulière et devrai pouvoir fonctionner sur les instances récentes de PostGreSQL. 
Pour repère à UCN la version utilisé est la version 13.