The software is easily extensible. 

### Remove a data source
If you are not interested in using one or more of the supplied data sources, just remove the respective folder from `src/main/resources/sparqlg` and the according controller in the package `eu.tib.controller`. There are no dependencies between queries of different data sources.

### Add a data source
Follow the steps to add a new data source:

* add a new folder named after your data source under `src/main/resources/sparqlg`.
* for every query add a folder and include a `sparql-generate-conf.json` (its structure is described on the [SPARQL-Generate website](https://ci.mines-stetienne.fr/sparql-generate/language-cli.html)).
* add a controller in `eu.tib.controller` that retrieves your input and calls your query like `responseService.buildResponse(queryid, input)`
  * `queryid` contains the path to your `sparql-generate-conf.json` within the resources folder.
  * `input` is a Map where you put your input values. Every key-value-pair will be available in your query as a binding, where `?key` will be replaced with `value`.
