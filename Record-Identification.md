Canadensys uses a combination of source file (Dwc-A) and core ID(unique ID within the scope of the Dwc-A) to uniquely identify a record within the Explorer. In the absence of an accepted globally unique ID mechanism, those values are the most stable identifiers.

The coreID represents the unique identifier inside an archive as defined in the column mapping in the IPT. It could represents the `catalogNumber` or the `occurrenceID`.

Canadensys accepts data(in Dwc-A format) from various sources and must offer some flexibility while being able to aggregate the records correctly. Data from observations differ in a lot of points from the data representing in specimen in a collection even if they are both an occurrence.

GBIF explained in a [blog post](http://gbif.blogspot.ca/2014/04/ipt-v21.html) why they were moving away of the triplet represented by `institutionCode`, `collectionCode`, and `catalogNumber`:
> ... is notoriously unstable since the codes are prone to change and in many cases are meaningless for datasets originating from outside of the museum collections community.