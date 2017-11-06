Before starting to construct our whole system we must think about the pieces that will conform it. This is the moment to reflect on which services we want to have running and the relationships between them. Also, one could think upfront which services to log (http logging), which services to save stats (docker cpu & mem stats), etc.

For example, after prior preparation, we know we want to have a **Spark** instance running, but supercharged with all the nice features (http log, db log and cpu stats).

Hence, for that we will need two **docker-spark** images, one for the *master* and for the *worker*, the **virtuoso** database, the **mu-swarm-logger-service** (for logging docker container events & cpu stats), and the **event-query**, **docker-watcher** & **har-transformation** images, all needed for HTTP logging.

