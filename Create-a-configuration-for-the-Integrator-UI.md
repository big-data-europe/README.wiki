The Integrator UI shows all the existing component dashboards in a unified interface. For each dashboard a menu item is shown in the navigation bar at the top. 

The BDE CSS style will be applied automatically on the dashboards. The pilot case partner needs to configure the dashboards and the order in which they should appear in the Integrator UI.

The configuration of the Integrator UI is done through a JSON file. There are two ways of adding new services to the Integrator UI, either using **iframes** or adding them as **ember engines**.

# How to add new services (Iframe)

  * Add the new service(s) to **docker-compose.yml** of the [app-bdi-ide](https://github.com/big-data-europe/app-bdi-ide) project or the container application, it is important to expose the **VIRTUAL_HOST** & **VIRTUAL_PORT** environment variables for the frontend application of those services, to be accessible by the integrator (e.g):

  ```yml
    new-service-frontend:
      image: bde2020/new-service-frontend:latest
    links:
      - csswrapper
      - identifier:backend
    expose:
      - "80"
    environment:
      VIRTUAL_HOST: "new-service.big-data-europe.aksw.org"
      VIRTUAL_PORT: "80"
  ```

  * Add an entry in **/etc/hosts** to point the url to localhost (or wherever your service is running) (e.g):

  ```sh
  127.0.0.1 workflow-builder.big-data-europe.aksw.org
  127.0.0.1 swarm-ui.big-data-europe.aksw.org
  127.0.0.1 kibana.big-data-europe.aksw.org
  (..)
  127.0.0.1 new-service.big-data-europe.aksw.org
  ```

  * Modify the file **user-interfaces** (in [app-bdi-ide](https://github.com/big-data-europe/app-bdi-ide) it is in the **config/integrator-ui/user-interfaces** path) to add a link to the new service in the integrator UI.

  ```json
  {
    "data": [
      ...etc .. ,
      {
        "id": 1,
        "type": "user-interfaces",
        "attributes": {
          "engine": false,
          "repo-name": "my-new-service",
          "label": "My new Service",
          "base-url": "http://new-service.big-data-europe.aksw.org/",
          "append-path": ""
        }
      }
    ]
  }
  ```


# How to add new services (ember-engines)

If the new service frontend to be added is an **ember-engine** instead of a standalone frontend image, the process is a little different. Since the engine is part of the integrator-ui (added as an addon), there is no longer need of adding a new service into the **docker-compose.yml** file, since it will be using the integrator-ui's nginx server.

Adding a new service involves changing the **config/integrator-ui/user-interfaces** file to instruct the integrator-ui that that piece is an engine.

```json
{
  "data": [
    ...etc .. ,
    {
      "id": 1,
      "type": "user-interfaces",
      "attributes": {
        "engine": true,
        "repo-name": "ember-stack-builder-frontend",
        "label": "Stack Builder",
        "base-url": "",
        "append-path": ""
      }
    }
  ]
}
```

Some remarks:

  * **engine**: it is set to true to specify this frontend piece is an engine.
  * **repo-name**: this is a little tricky. This name must match the name you use in the **router.js** file of your application, for it to create a link that matches with the name of the engine.
  * **base-url**: for engines it *must* be empty for the engines.