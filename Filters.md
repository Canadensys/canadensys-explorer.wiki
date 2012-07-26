Filters behavior and descriptions

## Filter suggestions
For some filters, a value suggestion list appears with the search box. This list is populated with the top 10 values for that filter (e.g. top 10 families). The top 10 is calculated based on the number of occurrences having that value. Once the user starts typing, the list is updated automatically with values that start with what the user has typed (e.g. top 10 families starting with "ca"). The user can select a value from the list. Doing so will populate the search box with the chosen value. The suggestion list is there for guidance only. For some filters, the user can submit an "incomplete" value if they want to (e.g. "Rosac").

## Filter translations
In order to query the data, the chosen filters must be translated into queries. To accomplish that, a simple rule is applied: all criteria are separated by 'OR' if they belong to the same field, and by 'AND' among different fields. So, if you filter for kingdom = 'Animalia', country = 'Canada', country = 'Norway', this will be interpreted as `kingdom = 'Animalia' AND (country = 'Canada' OR country = 'Norway')`.

## Supported filters and behavior
Section|Filter|DarwinCore term|Remarks|
:-----------|:-----------|:-----------|:-----------|
Dataset|Data publisher|institutioncode|selection only
Dataset|Dataset name|datasetname|selection only
Specimen|Collection code|collectioncode|selection only
Specimen|Catalognumber|catalognumber|%_
Specimen|Collector|recordedby|%_%, suggestions
Specimen|Collector number|recordnumber|%_
Classification|Scientific name|scientificname|_%, suggestions
Classification|Kingdom|kingdom|suggestions only
Classification|Phylum|phylum|suggestions only
Classification|Class|class|suggestions only
Classification|Order|order|suggestions only
Classification|Family|family|suggestions only
Classification|Taxon rank|taxonrank|suggestions only
Location|Continent|continent|suggestions only
Location|Country|country|suggestions only
Location|State/Province|stateprovince|suggestions only
Location|County|county|suggestions only
Location|Locality|locality|%_%
Location|Altitude|minimumelevationinmeters,maximumelevationinmeters|exact,between
Date|Date|eventdate|exact,between
Extra|Coordinates|-|boolean
Extra|Image(s)|-|boolean 

Legend: %\_ = ends with, \_% = starts with, %\_% = contains