***DRAFT STATUS, WILL BE FILLED IN WHEN THIS COMPONENT BECOMES SUPPORTED***

|                        |                                                                  |
| :--------------------- | ---------------------------------------------------------------- |
| Website                | http://spark.apache.org/                                         |
| Supported versions     | 1.5.1 (Hadoop 2.6)                                               |
| Current responsible(s) | Erika Pauwels @ TenForce -- erika.pauwels@tenforce.com           |
|                        | Aad Versteden @ TenForce -- aad.versteden@tenforce.com           |
| Docker image(s)        | bde2020/spark-master:1.5.1-hadoop2.6                             |
|                        | bde2020/spark-worker:1.5.1-hadoop2.6                             |
|                        | bde2020/spark-java-template:1.5.1-hadoop2.6                      |
| More info              | Demo: https://github.com/big-data-europe/demo-spark-sensor-data  |      
|                        |                                                                  |

# Short description

_Between one and five paragraphs describing what this component does, and why you want to use it_

# Example usage
Building and running your Spark application on top of the Spark cluster is as simple as extending a template Docker image. Check the template's README for further documentation.
* [Java template](https://github.com/big-data-europe/docker-spark/tree/master/template/java)
* Scala template (will be added soon)
* Python template (will be added soon)

The repository [big-data-europe/demo-spark-sensor-data](https://github.com/big-data-europe/demo-spark-sensor-data) contains a demo application in Java which also integrates with HDFS.

# Scaling
_Describe in short what our options are for scaling this component_
