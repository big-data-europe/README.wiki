Think about the dependencies between the images and/or manual actions in your pilot case. Which container depends on another container? Which (manual) actions must be executed before a container can start? Example dependencies could be: 

* The Spark master needs to be started before the Spark worker such that the Spark worker can register itself at the Spark master. 
* The input data needs to be loaded in HDFS before the Map Reduce algorithm starts computing. 

Based on these dependencies construct a pipeline flow. The flow determines the order of the services that needs to be started and the actions that need to be executed. For example, in the demo application the flow is:

1. Start HDFS
2. Start Spark
3. Put input file on HDFS
4. Compute aggregations
5. Get output from HDFS

You can configure your pipeline flow using the Pipeline Builder application. This application can run on your local machine. It must not run on the BDE platform. The application can be easily started using Docker Compose by executing the following commands:

```sh
$ git clone https://github.com/big-data-europe/app-pipeline-builder.git
$ cd app-pipeline-builder
$ docker-compose up -d  
```

The application should now be available at http://localhost:80.
