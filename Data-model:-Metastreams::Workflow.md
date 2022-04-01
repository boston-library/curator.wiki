Represents a set of workflow properties for Institution, Collection, DigitalObject, and FileSet objects.

Attributes:
| name | expected value | cardinality | required? | controlled? | controlled value source | content standard | searchable? | editable via API? |
|----------|----------|----------|----------|----------|----------|----------|----------|----------|
| ingest_origin | String | single | true |  |  |  |  |  |
| processing_state | String | single |  | true | ["initialized", "derivatives", "complete"] |  |  |  |
| publishing_state | String | single |  | true | ["draft", "review", "published"] |  |  | true |
