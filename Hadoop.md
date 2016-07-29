|                        |                                                                  |
| :--------------------- | ---------------------------------------------------------------- |
| Website                | _http://hadoop.apache.org/_                                      |
| Supported versions     | _2.7.1_                                                          |
|                        | 3.12, 5.18                                                       |
| Current responsible(s) | _Ivan Ermilov @ InfAI -- iermilov@informatik.uni-leipzig.de_     |
| Docker image(s)        | _organization/name:tag_                                          |
|                        | bde2020/hadoop-base:1.0.0-hadoop2.7.1                            |
|                        | bde2020/hadoop-namenode:1.0.0-hadoop2.7.1                        |
|                        | bde2020/hadoop-datanode:1.0.0-hadoop2.7.1                        |
|                        | bde2020/hadoop-resourcemanager:1.0.0-hadoop2.7.1                 |
|                        | bde2020/hadoop-historyserver:1.0.0-hadoop2.7.1                   |
|                        | bde2020/hadoop-nodemanager:1.0.0-hadoop2.7.1                     |
| More info              | _https://github.com/big-data-europe/docker-hadoop_               |
|                        |                                                                  |

# Short description

Hadoop is an open-source software framework for storing data and running applications on clusters of commodity hardware. It provides massive storage for any kind of data, enormous processing power and the ability to handle virtually limitless concurrent tasks or jobs.

# Example usage

To deploy an example HDFS cluster please refer to instructions on [github repo](https://github.com/big-data-europe/docker-hadoop)

# Scaling

Hadoop datanodes can be scaled by deploying hadoop-datanode docker containers on docker swarm nodes.
