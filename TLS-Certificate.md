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

## Generate new certificate using Docker (dedis/drand example)

1. Stop service running on port 80
```
$ docker stop nginx-beacon
```

2. Launch docker container and follow instructions:
```
$ docker pull certbot/certbot
$ mkdir -m 740 ~/letsencrypt-dedis
$ docker run -it -p 80:80 --volume ~/letsencrypt-dedis/:/etc/letsencrypt --privileged docker.io/certbot/certbot certonly
> 1: Spin up a temporary webserver (standalone)
> Enter email address: 
> (A)gree
> (Y)es to share email address
> Please enter in your domain name(s)
```

3. Change permissions and mode of folder
```
$ sudo chmod 740 -R ~/letsencrypt-dedis
$ sudo chown -R cgomez:cgomez ~/letsencrypt-dedis
```

4. Restart service running on port 80
```
$ docker start nginx-beacon
```
## Update certificate of server running in Docker container

1. Enter a console inside container: `$ docker exec -it <container-name> <bash|sh>`
2. Update certificate: `$ certbot renew`
3. Restart container: `$ docker restart <container-name>`