# Overview

The BDE platform consists of 4 layers: hardware, kernel, frameworks and applications. Each layer is shortly described below. A more extensive description on the platform architecture can be found in [WP3 Deliverable 3.3](http://www.big-data-europe.eu/wp-content/uploads/D3.3-Big_Data_Integrator_Deployment_and_Component_Interface_Specification.pdf).

![BDE Platform Architecture](http://i.imgsafe.org/3801e1b.png)

### Hardware layer
Hardware nodes which may be servers available in a data-center or hosted in the cloud.

### Kernel
[Apache Mesos](http://mesos.apache.org/) is an open-source cluster manager which ensures the separate nodes in the cluster behave as one big machine to the user. It can be thought of as a kernel for a distributed operating system. The cluster manager dispatches work to nodes in a transparent way and gets back work results. It also provides cluster maintenance operations like adding or removing nodes and rebalancing the work.

### Frameworks
On top of the kernel layer there is a service layer providing frameworks that integrate with the Mesos kernel. A number of frameworks are already [publicly available](http://mesos.apache.org/documentation/latest/frameworks/). The three frameworks that will be used on the BDE platform are:
* [Docker Swarm](https://docs.docker.com/swarm/): a clustering tool turning a pool of Docker hosts into a single virtual host
* [Marathon](https://mesosphere.github.io/marathon/): startup or init daemon for a distributed OS to deploy long-running services
* [Chronos](http://mesos.github.io/chronos/): cron daemon for a distributed OS

### Applications
An application running on the BDE platform can be seen as a pipeline consisting of multiple components, which are wired together in order to solve a specific Big Data problem. The components will be packaged in [Docker](https://www.docker.com/) containers. In order to encourage technology reuse and to facilitate the development of a component, the BDE platform will provide [base Docker images](https://hub.docker.com/r/bde2020/).

A base Docker image offers a template implementation for a specific technology. This template can be easily extended by a programmer with his own custom implementation to solve a particular problem. Should some base technology not be supported yet, a new base image can be built. The selection of technologies that will be provided as base images mainly depends on the pilot cases that need to be implemented. An overview of the supported components can be found [[here|Components]].

# Installation
### Manual
A manual installation guide of the platform can be found in [WP3 Deliverable 3.3, section 5.2 'HOWTO: Setup the Base Platform'](http://www.big-data-europe.eu/wp-content/uploads/D3.3-Big_Data_Integrator_Deployment_and_Component_Interface_Specification.pdf).

### Chef
See [big-data-europe/chef-base-platform-cookbook](https://github.com/big-data-europe/chef-base-platform-cookbook).

### Vagrant
See [big-data-europe/vagrant-mesos-multinode](https://github.com/big-data-europe/vagrant-mesos-multinode).