## Installation and Configuration
```
$ git clone https://github.com/dedis/drand
$ cd drand
$ docker build -t dedis/drand .
$ mkdir -m 740 $HOME/.drand
```
## Generate keypair
```
$ docker run --rm --name drand -p 8080:8080 --volume $HOME/.drand/:/root/.drand/ --privileged dedis/drand generate-keypair random.uchile.cl:8080
```
## Start daemon
```
$ docker run --rm --name drand -p 8080:8080 --volume $HOME/.drand/:/root/.drand/ --volume $HOME/letsencrypt-dedis/live/random.uchile.cl/fullchain.pem:/root/chain.pem --volume $HOME/letsencrypt-dedis/live/random.uchile.cl/privkey.pem:/root/privkey.pem --privileged -d dedis/drand start --tls-cert /root/chain.pem --tls-key /root/privkey.pem -l ":8080"
```
## Copy group files and start DKG process
```
$ docker cp group.toml drand:/root/
$ docker exec drand drand share /root/group.toml
```
## Update TLS certificate
```
$ PATH=$PATH:/home/cgomez/go/bin
$ drand stop
$ docker run --rm -e ADMIN_MAIL=cjgomez@uchile.cl -e DOMAIN=loe.random.uchile.cl -p 80:80 -v /beacon/letsencrypt-docker:/etc/letsencrypt mdiazcl/dockercrypt
$ sudo chown -R cgomez:beacon /beacon/letsencrypt-docker/
$ drand start --tls-cert /beacon/letsencrypt-docker/live/loe.random.uchile.cl/fullchain.pem --tls-key /beacon/letsencrypt-docker/live/loe.random.uchile.cl/privkey.pem --verbose --control 8888 --private-listen 0.0.0.0:8080 --metrics 127.0.0.1:9999 >> /beacon/drand-logs/mainnet.log 2>&1 &
```