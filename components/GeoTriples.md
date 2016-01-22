***DRAFT STATUS, WILL BE FILLED IN WHEN THIS COMPONENT BECOMES SUPPORTED***

|                        |                                                                  |
| :--------------------- | ---------------------------------------------------------------- |
| Website                | https://github.com/LinkedEOData/GeoTriples                       |
| Supported versions     | latest                                                           |
| Current responsible(s) | George Papadakis @ University of Athens -- gpapadis@di.uoa.gr    |
|                        | Erika Pauwels @ TenForce -- erika.pauwels@tenforce.com           |
|                        | Aad Versteden @ TenForce -- aad.versteden@tenforce.com           |
| Docker image(s)        | gpapadis84/geotriples                                            |
|                        | bde2020/spark-master:latest                                      |
|                        | bde2020/spark-base                                               |
| More info              | http://event.cwi.nl/terracognita2014/terra2014_3.pdf             |
|                        | http://ceur-ws.org/Vol-1272/paper_117.pdf                        |
|                        |                                                                  |

# Short description

GeoTriples is a tool that allows for transforming Earth Observation data and geospatial data into RDF graphs,
publishing them as Linked Open Geospatial Data. It goes beyond the state of the art by extending the R2RML
mapping language to be able to deal with the specificities of geospatial data. It is a semi-automated tool  that  allows  the  publication of geospatial information into an RDF graph using the state-of-the-art vocabularies like GeoSPARQL and stSPARQL, but at the same time it is not tightly coupled to a specific vocabulary.

# Example usage

It offers the following two functionalities for processing relational databases, shapefiles and XML files:

**Automatic generation of R2RML/RML mappings**
- Relational Database 
```bash
$ geotriples-cmd generate_mapping -b baseURI [-u user] [-p password] [-d driver] [-o mappingFile] [-rml] jdbcURL
```
- Shapefile
```bash
$ geotriples-cmd generate_mapping -b baseURI [-o mappingFile] [-rml] fileURL
```
- XML files (Only RML mappings)
```bash
$ geotriples-cmd generate_mapping -b baseURI [-o RMLmappingFile] [-rp rootpath] [-r rootelement] [-onlyns namespace] [-ns namespaces] [-x XSDfile] fileURL
```

**Transformation into RDF**
- Relational Database
```bash
$ geotriples-cmd dump_rdf [-rml] [-f format] [-b baseURI] [-o rdfoutfile]  -u user -p password -d driver -j jdbcURL inputmappingfile
```
- Shapefile
```bash
$ geotriples-cmd dump_rdf [-rml] [-f format] [-b baseURI] [-o rdfoutfile] [-s epsgcode] [-sh fileURL] inputmappingfile
```
- XML/JSON (using RML processor)
```bash
$ geotriples-cmd dump_rdf  -rml [-f format] [-b baseURI] [-o rdfoutfile] [-s epsgcode] inputRMLmappingfile
```

# Scaling

_Describe in short what our options are for scaling this component_
