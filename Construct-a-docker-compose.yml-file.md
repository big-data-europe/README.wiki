In the last step we will combine all the parts that are configured in the previous steps in a Docker Compose file. Before starting make sure you know the basics of the YAML format and Docker Compose. Next, use a copy of the docker-compose.yml that is available in the BDE Pipeline repository as a starting point for your pilot case's YAML file.    

First, add all the services you need for your pilot case under 'services' based on the image list created in step 1. Don't remove the services that are already configured in the YAML file. For each image you find a Docker Compose snippet which you can copy-paste into your docker-compose.yml in the image's README. If this should not be the case, contact the component responsible.    

Next, configure an INIT_DAEMON_STEP environment variable for each service that needs to communicate with the init daemon service. The value of the variable must be the code of the corresponding step as configured in your flow in step 4. A service can have only one INIT_DAEMON_STEP configured. This can be done in your Docker Compose file as follows:    

`services:`    
  `demo:`    
    `image: bde2020/demo-spark-sensor-data:2.0.0`    
    `environment:`    
      `INIT_DAEMON_STEP: compute_aggregations`    
    

It might be that some steps in your flow don't match a service in the docker-compose.yml. These are steps that will need to be finished manually by the pipeline executor when running the pipeline. It might also be the case that some services in the docker-compose.yml don't have an INIT_DAEMON_STEP configured. These are services that can start immediately without dependency on another service or action.    

Finally, configure a VIRTUAL_HOST and VIRTUAL_PORT environment variable for each service that needs to be accessible in the Integrator UI. The value of the VIRTUAL_HOST must be the base URI of the service as configured in the Integrator UI configuration in step 3. The value of the VIRTUAL_PORT variable must be the port on which the component's dashboard is available. For example, the Spark Master may have the following configuration:    

`services:`    
  `sparkmaster:`    
    `image: bde2020/spark-master:1.5.1-hadoop2.6`    
    `environment:`    
      `VIRTUAL_HOST: spark-master.example.big-data-europe.eu`    
      `VIRTUAL_PORT: 8080`    


That's it. You now have a Docker Compose pipeline that can run on the BDE platform!
