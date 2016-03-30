# Overview

The BDE platform consists of 3 layers: hardware, resource manager and applications. Each layer is shortly described below.

![BDE Platform Architecture](http://i.imgsafe.org/5c5d0c3.png)

### Hardware layer
Hardware nodes which may be servers available in a data-center or hosted in the cloud.

### Resource manager
[Docker Swarm](https://docs.docker.com/swarm/) is a clustering tool turning a pool of Docker hosts into a single virtual host. It serves the standard Docker API, so any tool that already communicates with a Docker daemon can use Swarm to transparently scale to multiple hosts.

### Applications
An application running on the BDE platform can be seen as a pipeline consisting of multiple components, which are wired together in order to solve a specific Big Data problem. The components will be packaged in [Docker](https://www.docker.com/) containers. In order to encourage technology reuse and to facilitate the development of a component, the BDE platform will provide [base Docker images](https://hub.docker.com/r/bde2020/).

A base Docker image offers a template implementation for a specific technology. This template can be easily extended by a programmer with his own custom implementation to solve a particular problem. Should some base technology not be supported yet, a new base image can be built. The selection of technologies that will be provided as base images mainly depends on the pilot cases that need to be implemented. An overview of the supported components can be found [[here|Components]].

#Installation
This guide describes how to install [Docker Swarm](https://docs.docker.com/swarm/) with [overlay networks](https://docs.docker.com/engine/userguide/networking/dockernetworks/#an-overlay-network) (i.e. a network spanning multiple nodes) on your cluster. The guide assumes 4 nodes are available running Ubuntu 14.04, 64-bit. For the sake of simplicity, the servers are referred as `node-{1,2,3,4}`.

All nodes, except `node-1`, will be part of the swarm. `Node-1` fulfills the role of primary Swarm manager and also runs a key-value store ([Consul](https://www.consul.io/)) to support overlay networks. If your cluster consists of more than 4 nodes, the remaining nodes will be similar to `node-{2,3,4}`. We will not use the [Mesos](http://mesos.apache.org/) scheduler, but the built-in Swarm scheduler.

_Tip: if you use AWS boxes, make sure to use the internal IP addresses to setup overlay networks and Swarm agents and to open the appropriate ports._

### Install Docker >=1.9

Upgrade kernel to >3.16 on each of the machines
```
$ sudo apt-get update
$ sudo apt-get install linux-image-generic-lts-vivid linux-headers-generic-lts-vivid
$ sudo reboot
$ uname -a
```

Install Docker >=1.9 on each of the machines
```
$ sudo apt-key adv --keyserver hkp://p80.pool.sks-keyservers.net:80 --recv-keys 58118E89F3A912897C070ADBF76221572C52609D
$ sudo nano /etc/apt/sources.list.d/docker.list
```

Add the following line to the file and save:
```
deb https://apt.dockerproject.org/repo ubuntu-trusty main
```

Update packages and install Docker
```
$ sudo apt-get update
$ sudo apt-get install linux-image-extra-$(uname -r)
$ sudo apt-get install docker-engine
```

### Enable overlay networks

Start consul key-value store on `node-1`
```
$ sudo docker run -d -p 8500:8500 -h consul --name consul progrium/consul -server -bootstrap
```

Update the Docker daemon options on each machine that will be part of the swarm (`node-2`, `node-3`, `node-4`). Open the file.
```
$ nano /etc/default/docker
```

Add the following line to the file and save. Note: replace `{node-1}` and `{node-x}` with the correct IP addresses.
```
DOCKER_OPTS="-H tcp://0.0.0.0:2375 -H unix:///var/run/docker.sock --cluster-store=consul://{node-1}:8500 --cluster-advertise={node-x}:2375”
```

Restart the Docker daemon
```
$ sudo service docker restart
```

### Setup Docker Swarm
Start a Swarm Agent container on each node that will join the swarm. So in our case, after this step, a container will be running on `node-2`, `node-3` and `node-4`. Note: replace `{node-1}` and `{node-x}` with the correct IP addresses. The name of the Docker container doesn't matter as long as it is unique.

```
$ sudo docker run --name {node-x} -d swarm join --advertise={node-x}:2375 consul://{node-1}:8500
```

Start the primary Swarm manager on `node-1`
``` 
$ sudo docker run --name swarm-manager-1 -d -p 4000:4000 swarm manage -H :4000 --replication --advertise {node-1}:4000 consul://{node-1}:8500
```

Start a secondary Swarm manager on `node-2`
```
$ sudo docker run --name swarm-manager-2 -d -p 4000:4000 swarm manage -H :4000 --replication --advertise {node-2}:4000 consul://{node-1}:8500
```

Validate the setup. The Docker info command should list each node in the swarm.
```
$ sudo docker run -H tcp://{node-1}:4000 info
```