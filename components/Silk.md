***DRAFT STATUS, WILL BE FILLED IN WHEN THIS COMPONENT BECOMES SUPPORTED***

|                        |                                                                  |
| :--------------------- | ---------------------------------------------------------------- |
| Website                | http://silkframework.org/                                        |
| Supported versions     | 2.6.1                                                            |
| Current responsible(s) | George Papadakis @ University of Athens -- gpapadis@di.uoa.gr    |
|                        | Erika Pauwels @ TenForce -- erika.pauwels@tenforce.com           |
|                        | Aad Versteden @ TenForce -- aad.versteden@tenforce.com           |
| Docker image(s)        | [big-data-europe/docker-silk-workbench](https://github.com/big-data-europe/docker-silk-workbench)                                        |
| More info              | http://silkframework.org                                         |
|                        | http://wifo5-03.informatik.uni-mannheim.de/bizer/pub/VolzBizerGaedkeKobilarov-ISWC2009-Silk.pdf |
|                        | http://events.linkeddata.org/ldow2009/papers/ldow2009_paper13.pdf|
|                        |                                                                  |

# Short description

Silk is an open source framework for integrating heterogeneous data sources that is based on the Linked Data paradigm. In more detail, Silk generates links between related data items within different Linked Data sources. It is also able to set RDF links from a data source to another one on the Web. It also applies data transformations to structured data sources. To perform these operations, Silk offers the declarative _Silk - Link Specification Language_ (**Silk-LSL**). With its help, developers can specify which types of RDF links should be discovered between data sources as well as which conditions data items must fulfill in order to be interlinked. These link conditions may combine various similarity metrics and can take the graph around a data item into account, which is addressed using an RDF path language. Silk accesses the data sources that should be interlinked via the SPARQL protocol and can thus be used against local as well as remote SPARQL endpoints. These link Specifications can be created through the graphical user interface of **Silk Workbench**, which has been dockerized here.

# Example usage

Run the docker image as follows:

    docker run -p 9000:9000 bde2020/docker-silk-workbench

Then, open your browser to 

    localhost:9000

# Scaling

Silk uses blocking to achieve scalability. See [here](http://wifo5-03.informatik.uni-mannheim.de/bizer/pub/IseleJentzschBizer-WebDB2011.pdf) for more details. 