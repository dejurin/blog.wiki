# For CentOS 6
1. First, we need to add the correct REMI repository and enable remi update, remi release and remi-php71 repository.
```
wget https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
wget http://rpms.remirepo.net/enterprise/remi-release-7.rpm
rpm -Uvh remi-release-7.rpm epel-release-latest-7.noarch.rpm
 
yum --enablerepo=remi update remi-release
yum --enablerepo=remi-php71
```
2. Now stop apache2 and remove the existing php package that comes with VestaCP
```
service httpd stop
yum -y remove php
```
3. Now install PHP 7.1 (you can install php 7.2, just set: php72)
```
export php7_ver=php71

yum install $php7_ver-php
yum install $php7_ver-php-pear $php7_ver-php-bcmath $php7_ver-php-pecl-jsond-devel $php7_ver-php-mysqlnd $php7_ver-php-gd $php7_ver-php-common $php7_ver-php-fpm $php7_ver-php-intl $php7_ver-php-cli $php7_ver-php $php7_ver-php-xml $php7_ver-php-opcache $php7_ver-php-pecl-apcu $php7_ver-php-pecl-jsond $php7_ver-php-pdo $php7_ver-php-gmp $php7_ver-php-process $php7_ver-php-pecl-imagick $php7_ver-php-devel $php7_ver-php-mbstring
```
4. After this step, all you need to do is stop the old php-fpm service and start the new one
```
service php-fpm stop
service php71-php-fpm start
```
5. At some point, you may also want to create a global alias ‘php’ to run php71 cli, like this
```
ln -s /usr/bin/php70 /usr/bin/php
```

Source: https://hasin.me/2015/12/06/upgrading-php-to-php7-0-in-a-centos-server-with-vesta-cp/

---

**UPD** 
# CentOS 7
https://vpsguide.net/tutorials/vps-tutorials/update-vestacp-to-php-71-centos/