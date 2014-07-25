This page explains the Canadensys-specific interpretation and implementation of DarwinCore terms in the Explorer.

# DarwinCore Archive
A DarwinCore Archive (Dwc-A) is the main unit of reference in the Explorer because the goal is to maintain synchrony with sources that produce these documents. In the absence of an accepted globally unique ID mechanism, we use a combination of source file (Dwc-A) and core ID to uniquely identify a record within the Explorer.

# DarwinCore Terms
## collection
A DarwinCore Archive may contain records from multiple collections (e.g. botanical or entomological collections).

DarwinCore definition:
* [collectionCode](http://rs.tdwg.org/dwc/terms/index.htm#collectionCode)
* [collectionID](http://rs.tdwg.org/dwc/terms/index.htm#collectionID)

## dataset
A DarwinCore Archive may contain multiple datasets (e.g. distinct groups of data representing insect surveys conducted in different years) and `datasetID` is not globally unique.

DarwinCore definition:
* [datasetID](http://rs.tdwg.org/dwc/terms/index.htm#datasetID)
* [datasetName](http://rs.tdwg.org/dwc/terms/index.htm#datasetName)

## institution
A DarwinCore Archive may contain records from multiple institutions. In most cases, `institutionCode` uniquely identifies an institution but this is not a guarantee.

DarwinCore definition:
* [institutionCode](http://rs.tdwg.org/dwc/terms/index.htm#institutionCode)
* [institutionID](http://rs.tdwg.org/dwc/terms/index.htm#institutionID)