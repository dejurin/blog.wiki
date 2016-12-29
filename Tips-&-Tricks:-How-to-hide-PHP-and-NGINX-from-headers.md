OS: Centos, CP: Vesta

# 1. Hide PHP
Find php.ini `php -i | grep "Loaded Configuration File"`

Edit `expose_php = Off`

# 2. Hide NGINX version
Edit nginx.conf `server_tokens off;`

`service nginx restart`

Check: `curl -I http://www.yoursite.com`

# 3. Hide NGINX full
`nginx -V` copy configurations
`service nginx stop`
For this Tricks you should recompile nginx.
`cd /root`

`wget http://nginx.org/download/nginx-1.10.2.tar.gz`

`tar -zxvf nginx-1.10.2.tar.gz`

`cd nginx-1.10.2`


`vi +49 src/http/ngx_http_header_filter_module.c`


`static char ngx_http_server_string[] = "Server: nginx" CRLF;`

`static char ngx_http_server_full_string[] = "Server: " NGINX_VER CRLF;`


`./configure ... `

`make`

`make install`

