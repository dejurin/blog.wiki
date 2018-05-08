Old: https://linode.com/docs/security/ssl/install-lets-encrypt-to-create-ssl-certificates/
Install with wildcard: https://levelup.gitconnected.com/how-to-get-certbot-wildcard-certificates-3d25618a81e0

---

```
./certbot-auto -d *.sub.example.com -d sub.example.com --manual --preferred-challenges dns-01 --server https://acme-v02.api.letsencrypt.org/directory certonly
```