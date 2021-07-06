The software is easily extensible. 

### Remove a data source
If you are not interested in using one or more of the supplied data sources, just remove the respective folder from `src/main/resources/sparqlg` and the according controller in the package `eu.tib.controller`. There are no dependencies between queries of different data sources.

### Add a datasource

* add a folder with your queries under src/main/resources/sparqlg and include a sparql-generate-conf.json (its structure is described on the sparql-generate website).
* add a controller in eu.tib.controller that retrieves your input and calls your query like responseService.buildResponse(queryid, input)

The connection between controller and the according query is made by the queryid. You need to supply the path within the resources folder to your sparql-generate-conf.json.\
Put your input into a Map and every key-value-pair will be available in your query as a binding, where ?key will be replaced with value.
