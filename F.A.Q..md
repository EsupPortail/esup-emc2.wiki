## À propos de l'installation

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

## Fonctionnement de l'attribution de rôles

* **Comment le rôle Agent est attribué "automatiquement" ?**

Le rôle comme d'autres rôles est un rôle dit automatique (rôle avec un engrenage plutôt qu'une personne). C'est à dire qu'il n'y a pas besoin (heureusement) de l'attribuer à la main dans l'interface des utilisateurs pour tous les agents.
<img width="1576" height="479" alt="Capture d’écran du 2026-02-27 10-05-59" src="https://github.com/user-attachments/assets/705177c4-8821-4bcc-bf70-8a2d93962e04" />

Le mécanisme d'attribution repose sur deux données :
 1. Dans la table utilisateur, il y a une colonne 'username' qui rempli lors de l'authentification de la personne sur le service.
 1. Dans la table agent, il y a une colonne 'login' qui doit être rempli avec le même username (par la synchronisation).
Lors de l'authentification EMC2 vérifie si l'utilisateur connecté est dans la table agent (en comparant  unicaen_utilisateur_user.username === agent.login ) et si c'est le cas l'application donne le rôle automatiquement.

