OS: Centos, CP: Vesta

# 1. Hide PHP
Find php.ini `php -i | grep "Loaded Configuration File"`

Edit expose_php = Off

# 2. Hide NGINX version
Edit nginx.conf server_tokens off; 

`service nginx restart`

Check: `curl -I http://www.yoursite.com`

# 3. Hide NGINX full

