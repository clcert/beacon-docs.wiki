# TLS beacon.clcert.cl Certificate

## How to generate a new certificate

Enter a `bash` console in `nginx-beacon` container: `$ docker exec -it nginx-beacon bash`

```
# certbot --authenticator webroot --installer nginx
> select domain that the certificate will be valid for
> enter email that will be notified for renewal dates (network engineer)
> (A)gree terms of Service
> 1: enter a new webroot
> webroot: /usr/share/nginx/html/beacon_home/
```