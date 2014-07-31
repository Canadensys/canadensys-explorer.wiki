Canadensys aggregates records from many Dwc-A documents and yet must faithfully present an identifier providers expect to see. We use a combination of source file (Dwc-A) and core ID (unique ID within the scope of the Dwc-A) to uniquely identify a record within the Explorer. The coreID represents the unique identifier inside an archive as defined in the column mapping in the IPT. Providers may use `catalogNumber` or the `occurrenceID`.

GBIF explained in a [blog post](http://gbif.blogspot.ca/2014/04/ipt-v21.html) why they were moving away of the triplet represented by `institutionCode`, `collectionCode`, and `catalogNumber`:
> ... is notoriously unstable since the codes are prone to change and in many cases are meaningless for datasets originating from outside of the museum collections community.

 The source file (Dwc-A) identifier is assigned by Canadensys when the file is registered for harvest. In most of the cases, the identifier is simply the name of the archive within the targeted IPT (e.g. .../ipt/archive.do?r=**bioug-specimens**). If the name is too vague, tool long or is conflicting with another resource, it could be adjusted by Canadensys.
