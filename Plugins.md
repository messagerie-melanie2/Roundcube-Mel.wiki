[Retour doc Webmail](https://forge.dgfip.finances.rie.gouv.fr/dinsic/mce/webmail/-/wikis/home) | [Retour doc MCE](https://forge.dgfip.finances.rie.gouv.fr/dinsic/mce/doc/-/wikis/home)

## Versions

Voici la liste des version PHP supportées officiellement en fonction des version du webmail

| Webmail | Developpement | Production |
| ------ | ------ | ------ |
| 24.2 | PHP 7.3 | |
| 24.1 | PHP 7.3 | PHP 7.3 |
| 1.4.8.2 | PHP 7.3 | PHP 7.0 |

## Configuration

### OPCache

Voici la configuration OPCache utilisée en production au MTES pour mise en cache et compilation des fichiers (cette configuration nécessite un Apache/NGinx reload pour valider des changements de code PHP)

```
; configuration for php opcache module
; priority=10
zend_extension=opcache.so

opcache.enable=1
opcache.enable_cli=1
opcache.memory_consumption=512
opcache.interned_strings_buffer=64
opcache.max_accelerated_files=7963
opcache.revalidate_freq=0
opcache.validate_timestamps=0
opcache.fast_shutdown=0
```

