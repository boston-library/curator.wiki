Data structure for descriptive identifier metadata.

**Attributes:**
| name | expected value | cardinality | required? | controlled? | controlled value source | content standard | searchable? | editable via API? |
|----------|----------|----------|----------|----------|----------|----------|----------|----------|
| label | String | single | true |  |  |  | true | true |
| type | String | single | true | true | DescriptiveFieldSets::IDENTIFIER_TYPES |  |  | true |
| invalid | Boolean | single |  |  |  |  |  | true |
