Before starting to construct our whole system we must think about the pieces that will conform it. This is the moment to reflect on which services we want to have running and the relationships between them. Also, one could think upfront which services to log (http logging), which services to save stats (docker cpu & mem stats), etc.

As an example, after prior preparation, we know we want to have two nice busybox images running, but supercharged with all the nice features (http log, db log and cpu stats).


```yml
version: "2"
services:
  # Triplestore database that will act as a single source of truth for our data.
  database:
    image: tenforce/virtuoso:1.3.0-virtuoso7.2.2
    environment:
      SPARQL_UPDATE: "true"
      DEFAULT_GRAPH: "http://mu.semte.ch/application"
    volumes:
      - ./data/db:/data
      - ./config/toLoad:/data/toLoad

  # Log container events from the docker daemon. 
  swarm-logger:
    image: bde2020/mu-swarm-logger-service:latest
    links:
      - database:database
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock

  # All event-query, docker-watcher & har-transformation
  # are for HTTP logging of containers.
  event-query:
    image: bde2020/mu-event-query-service
    links:
      - database:database
    volumes:
      - ./containers:/usr/src/app/containers/
    environment:
      SLEEP_PERIOD: '10'

  docker-watcher:
    image: bde2020/mu-docker-watcher-service
    volumes:
      - ./config/supervisord/supervisord.conf:/etc/supervisord.conf
      - ./containers:/app/containers
      - ./pcap:/app/pcap/
    network_mode: host
    environment:
      PCAP_READ_DIR: '/pcap'

  har-transformation:
    image: bde2020/mu-har-transformation-service
    volumes:
      - ./pcap:/app/pcap
      - ./har:/app/har
      - ./containers:/app/containers
      - ./backups:/app/backups
    links:
      - elasticsearch:elasticsearch
    environment:
      BU_DIR: "/app/backups"

  elasticsearch:
    image: elasticsearch:2.4.6
    command: elasticsearch -D network.host=0.0.0.0

  # Our useless services
  service1:
    image: busybox
    command: "sleep 60"
    labels:
      - "STATS=true" # Save container CPU stats in the DB
      - "LOG=true" # Save container events in the DB.
      - "logging=true" # Activate HTTP logging.

  service2:
    image: busybox
    command: "sleep 60"
    labels:
      - "STATS=true" # Save container CPU stats in the DB
      - "LOG=true" # Save container events in the DB.
      - "logging=true" # Activate HTTP logging.
```