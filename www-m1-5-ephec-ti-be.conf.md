    <VirtualHost *:80>
            ServerAdmin webmaster@m1-5.ephec-ti.be
	    ServerName www.m1-5.ephec-ti.be
            DocumentRoot /var/www/html/www/
            DirectoryIndex index.html

            ErrorLog ${APACHE_LOG_DIR}/error.log
            CustomLog ${APACHE_LOG_DIR}/access.log combined
    </VirtualHost>
    <VirtualHost *:443>
            ServerAdmin webmaster@m1-5.ephec-ti.be
            ServerName www.m1-5.ephec-ti.be
            DocumentRoot /var/www/html/www/
            DirectoryIndex index.html

           ErrorLog ${APACHE_LOG_DIR}/error.log
           CustomLog ${APACHE_LOG_DIR}/access.log combined
    </VirtualHost>

