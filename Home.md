# Documentation Bnum

Pages de documentation du Bnum

## Installation

### Pré-requis

Le Bnum MCE est basé sur le produit open-source Roundcube. Pour fonctionner voici les besoins :
 - serveur IMAP (Cyrus, Dovecot, ...), voir la partie [cœur de messagerie de la MCE](https://forge.dgfip.finances.rie.gouv.fr/dinsic/mce/doc/-/wikis/Le-coeur-de-messagerie/1-Description-du-coeur-de-messagerie) sur la forge MCE
 - serveur SMTP (Postfix, ...), voir la partie [cœur de messagerie de la MCE](https://forge.dgfip.finances.rie.gouv.fr/dinsic/mce/doc/-/wikis/Le-coeur-de-messagerie/1-Description-du-coeur-de-messagerie) sur la forge MCE
 - serveur d'annuaire LDAP (OpenLDAP, ...), voir la partie [annuaire technique de la MCE](https://forge.dgfip.finances.rie.gouv.fr/dinsic/mce/doc/-/wikis/Le-coeur-de-messagerie/2-L'annuaire-technique) sur la forge MCE
 - une base de données Postgresql (voir l'initialisation des schémas ci-dessous)
 - un serveur web (Apache, Nginx, ...), voir les recommandations de la MCE (voir [Apache](Apache) pour la configuration)
 - un serveur PHP, version recommandée actuelle : 7.3 (voir [php](php) pour plus de détails)
 - les modules php : json, ldap, pgsql, mbstring, curl, intl, xml, zip, soap, opcache
 - un environnement haute disponibilité : load balancer, reverse proxy, stockage partagé (pour les fichiers, ça peut être du NAS sinon ce sera en base de données), stockage de session (Redis, Memcache, ...)

### Mise en place

Récupérer la dernière [release](https://github.com/messagerie-melanie2/Roundcube-Mel/releases) depuis le dépôt webmail. L'installation se fera en fonction de l'environnement, mais la release peut directement être utilisé sur le serveur web configuré. Une fois le Bnum en place sur le serveur, il faut passer à la [Configuration](#configuration).

Une documentation d'installation complète est fournie par Roundcube : [documentation](https://github.com/roundcube/roundcubemail/wiki/Installation)

## Configuration

Plusieurs configurations sont nécessaires pour un fonctionnement optimal du Bnum : la configuration générale de Roundcube, la configuration des plugins, la configuration de l'ORM :

- Pour la configuration générale, voir [configuration Bnum](Configuration)
- Pour la configuration de l'ORM, voir [configuration orm](https://github.com/messagerie-melanie2/ORM-M2/wiki/Configuration-de-la-lib-ORM-0.6)
- Pour la configuration des plugins, voir [plugins du Bnum](Plugins)
- Pour la configuration PHP, voir [php](php)

## Base de données

### Initialisation

La première chose à faire est de créer une base de données "roundcube" ou "rcube" avec un utilisateur associé.

La base de données Roundcube (base uniquement dédiée au Bnum) s'initialise à partir du script *.initial.sql accessible dans le dossier [SQL](https://github.com/messagerie-melanie2/Roundcube-Mel/tree/dwp/SQL)

Par exemple pour une base de données PostgreSQL l'initialisation doit se faire à partir du fichier [postgres.initial.sql](https://github.com/messagerie-melanie2/Roundcube-Mel/blob/dwp/SQL/postgres.initial.sql)

### Mise à jour

Le schéma de la base de données Roundcube peut évoluer au fil du temps, il faut alors appliquer des mises à jour à partir des fichiers d'update. Tous les fichiers d'update sont trouvables dans le dossier ayant le nom du type de base de données, par exemple pour [PostgreSQL](https://github.com/messagerie-melanie2/Roundcube-Mel/tree/dwp/SQL/postgres).

Pour identifier les mises a jour à appliquer il est possible de se référer à la valeur de `roundcube-version` dans la table `system`. Tous les updates après cette date doivent être appliquer.

### Initialisation de la base de données de l'ORM

Pour un fonctionnement optimal du Bnum, une seconde base de données doit être initialisée. Il s'agit de la base de données de l'ORM permettant le stockage des agendas, contacts, tâches et espaces de travail des utilisateurs. Pour l'initialisation il faut suivre la [documentation de l'orm](https://github.com/messagerie-melanie2/ORM-M2/wiki/Initialisation-de-la-base-de-donn%C3%A9es-de-l'ORM).

## Liste des plugins

Voir [plugins du Bnum](Plugins)

## Développement

Une page de documentation dédiée au développement sur le Bnum est disponible ici : [documentation](https://messagerie-melanie2.github.io/Bnum/Documentation/)

Pour développer un plugin dans le Bnum, il faut utiliser le framework Roundcube associé  
Une documentation sur le développement et la mise en place d'un nouveau plugin est accessible ici : [Documentation_Roundcube_-_Developper_un_plugin.pdf](uploads/d95df05145c5341c7ce8e07e31b03828/Documentation_Roundcube_-_Developper_un_plugin.pdf)

Roundcube propose dans sa page wiki pas mal de documentation sur le développement autour du framework : [documentation](https://github.com/roundcube/roundcubemail/wiki#development)

## Documentations utilisateur

Plusieurs documentations utilisateur existent :
 * Documentation utilisateur par la communauté Roundcube (attention l'interface est assez différente de celle de la MCE) : [documentation](https://docs.roundcube.net/doc/help/1.0/fr_FR/)
 * Documentation utilisateur par le MTE : [documentation du Bnum](https://mel.din.developpement-durable.gouv.fr/aide/doc/bnum/)
 * L'aiguilleur du Bnum par le MTE : [aiguilleur du Bnum](https://fabrique-numerique.gitbook.io/bnum/dernieres-fonctionnalites/et-avant-.../version-janvier-2024)
 * Le MTE propose également une page d'aide générale avec un moteur de recherche : [page d'aide](https://mel.din.developpement-durable.gouv.fr/aide/)
