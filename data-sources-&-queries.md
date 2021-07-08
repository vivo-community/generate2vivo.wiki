### Datacite Commons
[Datacite Commons](https://commons.datacite.org/) is an interface to a so-called PID graph, that is a structure connecting different objects and each object is identified by 
a persistent identifier. In the case of Datacite Commons these objects and identifiers are organisation identified by its ROR, person identified by its ORCID and publication, dataset, software, funder identified by their DOI. 

The interesting objects and connections in this graph that we chose for the VIVO data ingest are organization, person and publications.\
**Available queries for Datacite Commons:**
- you may query organization, person or work individually 
- or query one connection and the linked objects via organizationPlusPeople or personPlusPublications 
- or query organizationPlusPeoplePlusPublications altogether

[[images/sources/DC.png]]


### ORCID
While [ORCID](https://orcid.org/) is 100% included in Datacite Commons, querying ORCID directly allows to specify the connections used to link an organization and its affiliated people as well as a person and their works.

**Available queries for ORCID:**
- personPlusWorks
- currentEmployeesPlusWorks

[[images/sources/ORCID.png]]


### Research Organization Registry (ROR)
While [ROR](https://ror.org/) is 100% included in Datacite Commons, in April of 2021 they announced a new relationship attribute in their metadata schema, which links different organizations. One type of relationship available is the child-parent-relationship that can be used to import an organization 
and the complete hierarchy of sub-organiations below it. This property is not yet included in Datacite Commons that is why ROR is queried directly.

**Available queries for ROR:**
* organization
* organizationPlusChildren

[[images/sources/ROR.png]]