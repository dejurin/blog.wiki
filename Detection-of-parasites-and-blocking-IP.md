### Find Top 10 IP Addresses Accessing Your Apache Web Server

`awk '{ print }' access.log.2016-05-08 | sort | uniq -c | sort -nr | head -n 10`

### BLOCK

`iptables -I INPUT -s 176.36.153.172 -j DROP `

### UNBLOCK

`iptables -D INPUT -s 176.36.153.172 -j DROP`

---
Read more: https://www.tecmint.com/find-top-ip-address-accessing-apache-web-server/