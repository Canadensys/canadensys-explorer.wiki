_This section includes documentation for developers who wants to modify the Explorer source code._
# How to add new filter

## Prerequisites
* Ensure the field you want to add a filter on is available in [OccurrenceModel](https://github.com/WingLongitude/liger-data-access/blob/master/src/main/java/net/canadensys/dataportal/occurrence/model/OccurrenceModel.java) class.
* Ensure this field is properly filled by lontra [OccurrenceProcessor](https://github.com/WingLongitude/lontra-harvester/blob/master/lontra-harvester-lib/src/main/java/net/canadensys/harvester/occurrence/processor/OccurrenceProcessor.java) class.

Classes involved : SearchServiceConfig, OccurrenceSearchableFieldBuilder