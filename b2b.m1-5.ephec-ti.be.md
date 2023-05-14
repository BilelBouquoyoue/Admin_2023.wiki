    <VirtualHost *:80>
            ServerAdmin webmaster@m1-5.ephec-ti.be
	    ServerName b2b.m1-5.ephec-ti.be
            DocumentRoot /var/www/html/b2b/
            DirectoryIndex b2b.php

            ErrorLog ${APACHE_LOG_DIR}/error.log
            CustomLog ${APACHE_LOG_DIR}/access.log combined
    </VirtualHost>
    <VirtualHost *:443>
            ServerAdmin webmaster@m1-5.ephec-ti.be
            ServerName b2b.m1-5.ephec-ti.be
            DocumentRoot /var/www/html/b2b/
            DirectoryIndex b2b.php

            ErrorLog ${APACHE_LOG_DIR}/error.log
            CustomLog ${APACHE_LOG_DIR}/access.log combined
    </VirtualHost>
