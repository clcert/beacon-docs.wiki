Installation and Configuration
```
$ git clone https://github.com/dedis/drand
$ cd drand
$ docker build -t dedis/drand .
$ mkdir -m 740 $HOME/.drand
```
Generate keypair
```
$ docker run --rm --name drand -p 8080:8080 --volume $HOME/.drand/:/root/.drand/ --privileged dedis/drand generate-keypair random.uchile.cl:8080
```
Start daemon
```
$ docker run --rm --name drand -p 8080:8080 --volume $HOME/.drand/:/root/.drand/ --volume $HOME/letsencrypt-dedis/live/random.uchile.cl/fullchain.pem:/root/chain.pem --volume $HOME/letsencrypt-dedis/live/random.uchile.cl/privkey.pem:/root/privkey.pem --privileged -d dedis/drand start --tls-cert /root/chain.pem --tls-key /root/privkey.pem -l ":8080"
```
Copy group files and start DKG process
```
$ docker cp group.toml drand:/root/
$ docker cp small_active.toml drand:/root/
$ docker exec drand drand share --from /root/small_active.toml /root/group.toml
```