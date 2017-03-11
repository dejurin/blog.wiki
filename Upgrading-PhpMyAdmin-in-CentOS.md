1) Make backup of PhpMyAdmin (In case we do anything wrong).

`mkdir /home/phpmyadmin_backup`
`cp -rv /usr/local/apache/htdocs/phpMyAdmin/* /home/phpmyadmin_backup`

2) Download and extract PhpMyAdmin.

`wget https://files.phpmyadmin.net/phpMyAdmin/4.4.14.1/phpMyAdmin-4.4.14.1-all-languages.tar.gz`
`tar zxvf phpMyAdmin-4.4.14.1-all-languages.tar.gz`
`cd phpMyAdmin-4.4.14.1-all-languages`

3) Move all files to old PhpMyAdmin folder.

`yes | cp -rv * /usr/local/apache/htdocs/phpMyAdmin/`

4) Correct permission of all the files.

`cd /usr/local/apache/htdocs/phpMyAdmin/`
`chown -R nobody:nobody *`

5) Restart Apache.

`service httpd restart`