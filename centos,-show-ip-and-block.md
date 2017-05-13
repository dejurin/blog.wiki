`cut -f 1 -d " " /var/log/nginx/access.log|sort| uniq -c|sort -n`

`iptables -A INPUT -s $IP -j DROP`
`service iptables save`