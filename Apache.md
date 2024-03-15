## Configuration

### VirtualHost

Création d'une virtualhost pour l'hébergement du Bnum

```
NameVirtualHost *:443
<VirtualHost *:443>
        ServerName <bnum.url>

        DocumentRoot  /var/www/roundcube

        IndexIgnore *
        DirectoryIndex index.php index.html
        SSLEngine on
        SSLCertificateKeyFile /etc/certs/<certificate-key-file>.pem
        SSLCertificateFile /etc/certs/<certificate-file>.pem
        SSLCACertificateFile /etc/certs/<ca-certificate-file>.pem

        SSLProxyEngine On
</VirtualHost>
```

### Cache

Certains fichiers du Bnum peuvent être mis en cache dans le navigateur pour améliorer les performances de navigation. Pour cela une configuration Apache particulière doit être mise en place, afin d'indiquer au navigateur quel fichier il peut garder en cache et pendant combien de temps

Voici la configuration de cache recommandée a ajouter à la VirtualHost 

```
		<IfModule mod_headers.c>
			# replace 'append' with 'merge' for Apache version 2.2.9 and later
			#Header merge Cache-Control public env=!NO_CACHE
                        <FilesMatch "\\.(ico|jpe?g|png|gif|swf)$">
                                Header set Cache-Control "max-age=2592000, public"
                        </FilesMatch>

                        <FilesMatch "\\.(css)$">
                                Header set Cache-Control "max-age=604800, public"
                        </FilesMatch>

                        <FilesMatch "\\.(js)$">
                                Header set Cache-Control "max-age=216000, private"
                        </FilesMatch>

                        <FilesMatch "\\.(x?html?)$">
                                Header set Cache-Control "max-age=600, private, must-revalidate"
                        </FilesMatch>
		</IfModule>

		<IfModule mod_expires.c>
			ExpiresActive On
			ExpiresDefault "access plus 2 month"
		</IfModule>

		FileETag MTime Size

		<IfModule mod_autoindex.c>
			Options -Indexes
		</IfModule>

```
