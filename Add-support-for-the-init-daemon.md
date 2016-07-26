When executing docker-compose up, all services listed in your docker-compose file will start immediately. As a consequence, some containers may fail as they depend on other containers which are not fully started or require (manual) actions to be executed first. We have resolved this by integrating an [init daemon service](https://github.com/big-data-europe/mu-init-daemon-service) in the application pipeline. The support for the init daemon service should be added by the component responsible.
The init daemon keeps track of the dependencies between containers/actions and orchestrates the startup of the services. Each service must therefore report its status to the init daemon and check with the init daemon service whether it can start. To this end the init daemon service provides 3 REST calls:    
-GET /canStart   
Validate if a given step (specified by its code) of a pipeline can be started. The step is specified through the step query param. Returns "true" or "false" as text/plain on success.
E.g. /canStart?step="compute_aggregations"   
-PUT /execute   
Start the execution of a step in a pipeline. The step is specified through the step query param. Returns 204 on success.   
E.g. /execute?step="compute_aggregations"   
-PUT /finish   
Finish the execution of a step in a pipeline. The step is specified through the step query param. Returns 204 on success.
E.g. /finish?step="compute_aggregations"   

Each Docker image (or one of its parent images) used in your pilot case must support the init daemon service. I.e.:   
the container must check with the init daemon service whether it can start before starting   
the container must report to the init daemon service when it has started   
the container must report to the init daemon service when it has finished   
  
E.g. the Spark submit image, which is a parent of the demo-spark-sensor-data image, supports the init daemon in its startup script. The relevant lines are highlighted in the code snippet below:

