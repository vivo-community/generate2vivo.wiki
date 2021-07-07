Queries from a data source are typically divided into three steps: source, extraction, vivo-rdf.
* source: this query only loads data from a source, e.g. via the source command or HTTP GET/POST
* mapping: this query extracts the relevant properties from the retrieved data and binds them to variables
* vivo-rdf: this query defines the VIVO objects and puts the extracted properties into the RDF statements

This structure has the following advantages:
* sometimes a source query can be skipped, if the data was already loaded by a previous query
* all RDF statements for VIVO are in a central folder and can be reused