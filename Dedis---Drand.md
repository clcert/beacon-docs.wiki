Installation and Configuration
```
$ git clone https://github.com/dedis/drand
$ cd drand
$ docker build -t dedis/drand .
$ mkdir -m 740 $HOME/.drand
```
Generate keypair
```
$ docker run --rm --name drand -p 8080:8080 --volume $HOME/.drand/:/root/.drand/ --volume $HOME/letsencrypt/live/beacon.clcert.cl/fullchain.pem:/root/chain.pem --volume $HOME/letsencrypt/live/beacon.clcert.cl/privkey.pem:/root/privkey.pem --privileged dedis/drand generate-keypair random.uchile.cl:8080
```
Start daemon
```
$ docker run --rm --name drand -p 8080:8080 --volume $HOME/.drand/:/root/.drand/ --volume $HOME/letsencrypt/live/beacon.clcert.cl/fullchain.pem:/root/chain.pem --volume $HOME/letsencrypt/live/beacon.clcert.cl/privkey.pem:/root/privkey.pem --privileged -d dedis/drand start --tls-cert /root/chain.pem --tls-key /root/privkey.pem
```