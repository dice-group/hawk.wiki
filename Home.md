Welcome to the hawk wiki!

### Installation

```Shell
git clone https://github.com/AKSW/hawk.git
```

After cloning make sure the class src/main/java/org/aksw/hawk/querybuilding/SPARQL.java points to a valid endpoint (FUSEKI + full-text-feature-activated). For setting up local Fuseki Endpoint see next step.

Run HAWK via src/main/java/org/aksw/hawk/Hawk.java

### Setting up your own Fuseki Endpoint
Download jena + fuseki: http://jena.apache.org/

A example assembler file for fuseki can be found here: https://github.com/AKSW/hawk/blob/master/scripts/fuseki_hawk_assembler.ttl 

To index run the following script: 

```Shell
apache-jena-2.12.1/bin/tdbloader2 --loc=dbpediatbd dbpedia_3.9.owl disambiguations_en.ttl instance_types_en.ttl long_abstracts_en.ttl pagerank_en_3.9.ttl pnd_en.ttl en_surface_forms.newer labels_en.ttl mappingbased_properties_en.ttl persondata_en.ttl redirect_resolved.ttl.newer specific_mappingbased_properties_en.ttl

java -Xmx6G -cp jena-fuseki-1.1.1/fuseki-server.jar jena.textindexer --desc=hawk_assembler.ttl
```

Data can be found here: http://139.18.2.164/rusbeck/hawk/

Start the server via:

```Shell
./fuseki-server --conf=hawk_assembler.ttl

```

If you encounter performance issues, go to the scripts of Jena Fuseki and increase the amount of available RAM (e.g., -Xmx6G).