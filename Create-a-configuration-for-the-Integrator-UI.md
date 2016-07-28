The Integrator UI shows all the existing component dashboards in a unified interface. For each dashboard a menu item is shown in the navigation bar at the top. The BDE CSS style will be applied automatically on the dashboards. The pilot case partner needs to configure the dashboards and the order in which they should appear in the Integrator UI.
The configuration of the Integrator UI is done through a JSON file. An example is available in the demo application. For each menu item a JSON object must be added to the data array as follows:

 ```` {````    
    ````"id": 1,  # order of the menu item in the list````    
    ````"type": "user-interfaces",  # type should always be 'user-interfaces'````    
    ````"attributes": {````    
      ````"label": "Spark Master", # label of the menu item````    
      ````"base-url": "http://spark-master.demo.big-data-europe.local"````    
              ````# URL of the menu item````    
              ````# Must be a subdomain of the pilot root DNS name````    
    ````}````    
  ````}````    