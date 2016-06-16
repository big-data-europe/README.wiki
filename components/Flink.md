|                        |                                                                  |
| :--------------------- | ---------------------------------------------------------------- |
| Website                | http://flink.apache.org/                                         |
| Supported versions     | 0.10.1 (Hadoop 2.7)                                              |
| Current responsible(s) | Gezim Sejdiu @ InfAI/UBO -- g.sejdiu@gmail.com                   |
|                        | Hajira Jabeen  @ InfAI/UBO -- jabeen@cs.uni-.bonn.de             |
|                        | Ivan Ermilov @ InfAI -- earthquakesan@gmail.com                  |
| Docker image(s)        | [bde2020/flink-master:0.10.1-hadoop2.7](https://hub.docker.com/r/bde2020/flink-master/)                              |
|                        | [bde2020/flink-worker:0.10.1-hadoop2.7](https://hub.docker.com/r/bde2020/flink-worker/)                           |
|                        | [bde2020/flink-submit:0.10.1-hadoop2.7](https://hub.docker.com/r/bde2020/flink-submit/)                           |
|                        | [bde2020/flink-maven-template:0.10.1-hadoop2.7](https://hub.docker.com/r/bde2020/flink-maven-template/)                            |
| More info              | https://ci.apache.org/projects/flink/flink-docs-release-0.10/apis/programming_guide.html                                                            |
|                        |                                                                  |


# Short description

**Apache Flink** is an open source platform for distributed stream and batch data processing.

**Flink’s core** is a [streaming dataflow engine](http://flink.apache.org/features.html#unified-stream-amp-batch-processing) that provides data distribution, communication, and fault tolerance for distributed computations over data streams.

Flink includes several APIs for creating applications that use the Flink engine:

* [DataSet API](http://flink.apache.org/features.html#dataset-api) for static data embedded in Java, Scala, and Python,
* [DataStream API](http://flink.apache.org/features.html#datastream-api) for unbounded streams embedded in Java and Scala, and
* [Table API](http://flink.apache.org/features.html#table-api) with a SQL-like expression language embedded in Java and Scala.

Flink also bundles libraries for domain-specific use cases:

* [Machine Learning library](http://flink.apache.org/features.html#machine-learning-library), and
* [Gelly](http://flink.apache.org/features.html#graph-api-amp-library-gelly), a graph processing API and library.

You can **integrate** Flink easily with other well-known open source systems both for [data input and output](http://flink.apache.org/features.html#deployment-and-integration) as well as [deployment](http://flink.apache.org/features.html#deployment-and-integration).

# Example usage
Building and running your Flink application on top of the Flink cluster can be done by extending a template Docker image. Check the template's README for further documentation.
* [Maven template](https://github.com/big-data-europe/docker-flink/tree/master/template/maven)

# Scaling

[DataSet](http://flink.apache.org/features.html#dataset-api) and [DataStream](http://flink.apache.org/features.html#datastream-api) are fault-tolerant collections of elements that can be operated on in parallel. As a consequence, Flink applications scale automatically when augmenting the number of Flink worker nodes in the cluster.