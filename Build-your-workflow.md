The workflow builder allows you to specify in which sequence your services should start. 

1. Browse to the [workflow builder](http://integrator-ui.big-data-europe.aksw.org/workflow-builder?activeId=2&appendPath=).
2. Create a new workflow and link it to an existing stack's docker-compose file.
3. Create your steps and manage the order in which they should be completed.
4. Edit your docker-compose file and add the necessary properties: 
```
services:
  my-service:
    environment:
      INIT_DAEMON_STEP: step_1
    networks: 
      - default
      - initdaemon
networks:
  initdaemon:
    external:
      name: bdiplatform_initdaemon
```

Now that the workflow and steps are created and your service has joined the init-daemon network, the init-daemon is ready to manage your workflow. 

You could for exemple ask if our service is ready to be started as follows:
`curl http://initdaemon/canExecute?step=step_1`

***
**[[Implementing Pilot on BDI Platform]]**
1. [[Install the BDI Platform]]
2. [[Prepare your stack]]  
3. **[[Build your workflow]]**
4. [[Start a new pipeline]]