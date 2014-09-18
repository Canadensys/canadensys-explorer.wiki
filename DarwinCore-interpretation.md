This page explains the Canadensys-specific interpretation and implementation of DarwinCore terms in the Explorer.

# DarwinCore Archive
A DarwinCore Archive (Dwc-A) is the main unit of reference in the Explorer because the goal is to maintain synchrony with sources that produce these documents. In the absence of an accepted globally unique ID mechanism, we use a combination of source file (Dwc-A) and core ID to uniquely identify a record within the Explorer.

# DarwinCore Terms
## collection
A DarwinCore Archive may contain records from multiple collections (e.g. botanical or entomological collections).

* [collectionCode](http://rs.tdwg.org/dwc/terms/index.htm#collectionCode): The name, acronym, coden, or initialism identifying the collection or data set from which the record was derived. **Canadensys recommends using the coden for the collection if known**, e.g. MT 
* [collectionID](http://rs.tdwg.org/dwc/terms/index.htm#collectionID): An identifier for the collection or dataset from which the record was derived. For physical specimens, the recommended best practice is to use the identifier in a collections registry. e.g. urn:lsid:biocol.org:col:14437

## dataset
A DarwinCore Archive may contain multiple datasets (e.g. distinct groups of data representing insect surveys conducted in different years) and `datasetID` is not globally unique.

* [datasetID](http://rs.tdwg.org/dwc/terms/index.htm#datasetID): An identifier for the set of data. May be a global unique identifier or an identifier specific to a collection or institution. **Canadensys recommends using a URL for a collection's web page, which may be the Integrated Publishing Toolkit where the Darwin Core Archive is served or a recognized global unique identifier such as a DOI**, e.g. http://dataset.canadensys.net/mt-specimens
* [datasetName](http://rs.tdwg.org/dwc/terms/index.htm#datasetName): The name identifying the data set from which the record was derived. **Canadensys recommends using the name of the collection along with its coden in brackets,** e.g. Marie-Victorin Herbarium (MT)

## institution
A DarwinCore Archive may contain records from multiple institutions. In most cases, `institutionCode` uniquely identifies an institution but this is not a guarantee.

* [institutionCode](http://rs.tdwg.org/dwc/terms/index.htm#institutionCode): The name (or acronym) in use by the institution having custody of the object(s) or information referred to in the record. **Canadensys recommends using the name of the institution in full,** e.g. Université de Montréal Biodiversity Centre
* [institutionID](http://rs.tdwg.org/dwc/terms/index.htm#institutionID): An identifier for the institution having custody of the object(s) or information referred to in the record.
* [ownerInstitutionCode](http://rs.tdwg.org/dwc/terms/index.htm#ownerInstitutionCode): The name (or acronym) in use by the institution having ownership of the object(s) or information referred to in the record. **Canadensys recommends that the institution be written in full,** e.g. Université de Montréal Biodiversity Centre

## rights

* [rights](http://rs.tdwg.org/dwc/terms/index.htm#dcterms:rights): Information about rights held in and over the resource. Typically, rights information includes a statement about various property rights associated with the resource, including intellectual property rights. **Canadensys [recommends CC0](http://www.canadensys.net/2012/why-we-should-publish-our-data-under-cc0) along with a URL to expected community norms,** e.g. http://creativecommons.org/publicdomain/zero/1.0/ & http://www.canadensys.net/norms
* [rightsHolder](http://rs.tdwg.org/dwc/terms/index.htm#dcterms:rightsHolder): A person or organization owning or managing rights over the resource. **Canadensys recommends stating who or what organization waived their rights to the data,** e.g. Université de Montréal Biodiversity Centre

## event
* [verbatimEventDate](http://rs.tdwg.org/dwc/terms/index.htm#dcterms:verbatimEventDate): Information about the date as it was originally represented (e.g. on the label).
* [year](http://rs.tdwg.org/dwc/terms/index.htm#dcterms:year),[month](http://rs.tdwg.org/dwc/terms/index.htm#dcterms:month),[day](http://rs.tdwg.org/dwc/terms/index.htm#dcterms:day): Preferred representation for a single day event. Partial date can also be represented.
* [eventDate](http://rs.tdwg.org/dwc/terms/index.htm#dcterms:eventDate): Information about the event date or interval preferably using [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601). Partial dates should use the following notation 'YYYY-MM' for month precision or 'YYYY' for year only precision. For date intervals, we suggest the following notation: 'YYYY-MM-DD/YYYY-MM-DD'.