Source: https://dev.to/nabbisen/let-s-encrypt-wildcard-certificate-with-certbot-plo

```
certbot certonly --manual --preferred-challenges dns --server https://acme-v02.api.letsencrypt.org/directory --manual-public-ip-logging-ok -d '*.<your.domain>' -d <your.domain>
```