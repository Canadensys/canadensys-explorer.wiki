This page explains the Canadensys-specific interpretation and implementation of DarwinCore terms in the Explorer.

# DarwinCore Archive
A DarwinCore Archive (Dwc-A) is the main unit of reference in the Explorer because the goal is to maintain synchrony with sources that produce these documents. In the absence of an accepted globally unique ID mechanism, we use a combination of source file (Dwc-A) and core ID to uniquely identify a record within the Explorer.

# DarwinCore terms
## collection
A DarwinCore Archive may contains records from multiple collection (e.g. insects survey for 2010 and 2011)

DarwinCore definition:
* [collectionCode](http://rs.tdwg.org/dwc/terms/index.htm#collectionCode)
* [collectionID](http://rs.tdwg.org/dwc/terms/index.htm#collectionID)

## dataset
A DarwinCore Archive may contains multiple datasets and `datasetID` are not globally unique.

DarwinCore definition:
* [datasetID](http://rs.tdwg.org/dwc/terms/index.htm#datasetID)
* [datasetName](http://rs.tdwg.org/dwc/terms/index.htm#datasetName)

## institution
A DarwinCore Archive may contains record from multiple institution. In most of the cases, `institutionCode` uniquely identify an institution but this is not guarantee.

DarwinCore definition:
* [institutionCode](http://rs.tdwg.org/dwc/terms/index.htm#institutionCode)
* [institutionID](http://rs.tdwg.org/dwc/terms/index.htm#institutionID)