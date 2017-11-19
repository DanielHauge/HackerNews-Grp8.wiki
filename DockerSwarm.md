### Docker machine
Docker machine is a way to easily spin up a ubuntu machine with docker installed. This can be done on virtual box, amazon web services, digitalocean or other providers. (ea: just like vagrant, but limited to machines with docker).

##### Create machine:
Run the following command to start a droplet docker-machine

```
docker-machine create --driver digitalocean --engine-opt experimental --engine-opt metrics-addr=0.0.0.0:4999 --digitalocean-access-token=XXXXX --digitalocean-region ams3 vmname
```

To create a virtualbox docker-machine type the following

```
docker-machine create --driver virtualbox --engine-opt experimental --engine-opt metrics-addr=0.0.0.0:4999 vmname
```

##### Adding excisting machine with docker-machine

Type in the following
```
$ docker-machine create \
> --driver generic \
> --generic-ip-address=165.227.151.217 \
> --generic-ssh-key ~/.ssh/id_rsa \
> --generic-ssh-user root \
> HackerNewsSite
```
If things aren't done automaticly you can force a regeneration of certs with:
```
docker-machine regenerate-certs hackerNewsSite
```

To upgrade a docker-machine do:
```
docker-machine upgrade vmname
```

##### Managing and Accesing.
To list all docker-machines you have available, type in:
```
docker-machine ls
```
To ssh into the machine, type in:
```
docker-machine ssh vmname
```

### Initializing Docker Swarm

To start a docker-swarm do the following:

- ssh into the machine with docker that you want to start the swarm from, this will mean it will also be the first manager node in the cluster.
- type in the following command: ```docker swarm init```

Example output: 

```
Error response from daemon: could not choose an IP address to advertise since this system has multiple addresses on interface eth0 (188.166.68.35 and 10.18.0.5) - specify one with --advertise-addr
```

- Now choose the correct IP with --advertise-addr: ```docker swarm init --advertise-addr 188.166.68.35```

With this, we have just created the docker swarm and set the first node as the manager. 

### Add nodes to cluster

To generate tokens for worker nodes to join this cluster do the following:

```
docker swarm join-token worker
```

and copy the command:

```
docker swarm join --token SWMTKN-1-57xepolnmpj36i9n9wotr1hyty0uc9kvg9k4ib5lbnqxqs4xss-2flefcg17s3fhnaf8wrhwzd57 188.166.68.35:2377
```

and post it in the docker-machine you want to join with.

### Managing the swarm
To manage the swarm, you will need to be in a manager node (ssh into docker machine that is manager of swarm)

#### Adding Services
Services are just like running a docker container. But the service can be scaled very easily in size and across different nodes (machines with docker installed)

To create service:

```
docker service create --name servicename --publish 9191:9191 danielhauge/gowebapi
```

#### Managing services
- To list all services

```
docker service ls
```

- List all tasks that service is running and on what nodes that task is running (tasks = containers, node = machine) 

```
docker service ps servicename
```

- Indepth view at service configuration

```
docker service inspect servicename
```

- To update a service (deploy new version, rolling updates)

```
docker service update --image danielhauge/gowebapi:latest servicename
```

- To scale service

```
docker service scale servicename=6
```

#### Advanced
##### Configurations:
If you want to have something like a configuration which should be shared inside the tasks of the service do the following:
```
docker config create promconfig prometheus.yml
```
Then use it as follows:
```
docker service create --name prometheus --config src=promconfig,target=/etc/prometheus/prometheus.yml -p 9090:9090 --network docker-monitoring prom/prometheus
```

##### Updating services
To update allready estabilshed services or add additional options do the following:
```
docker service update --log-driver json-file Database-Insert
```
See all service update options here: [Here](https://docs.docker.com/engine/reference/commandline/service_update/)