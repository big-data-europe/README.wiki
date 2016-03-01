|                        |                                                                  |
| :--------------------- | ---------------------------------------------------------------- |
| Website                | http://virtuoso.openlinksw.com/                                  |
| Supported versions     | 7.2.0                                                            |
| Current responsible(s) | Erika Pauwels @ TenForce -- erika.pauwels@tenforce.com           |
| Docker image(s)        | [tenforce/virtuoso-v7.2.0-latest](https://hub.docker.com/r/tenforce/virtuoso/)                                  |
| More info              | https://github.com/openlink/virtuoso-opensource                  |
|                        |                                                                  |

# Short description

Database management systems for data that is modelled using RDF, backed by an RDBMS. It is available in open-source and commercial editions. The RDF data can be queried using [SPARQL](http://www.w3.org/TR/2013/REC-sparql11-overview-20130321/). Next to RDF, Virtuoso also provides the functionality of a traditional RDBMS.

# Example usage

Instructions to start a Virtuoso Docker container can be found in the [README of tenforce/docker-virtuoso](https://github.com/tenforce/docker-virtuoso). This README also describes how to load and dump data to/from the triple store. The Virtuoso SPARQL endpoint is available at `/sparql`.

# Scaling

Scaling features are only available in the commercial editions of Virtuoso. The open-source edition doesn't offer this. A user can manually setup scaling by replicating the triple store with shared volumes and putting a load-balancer in front.