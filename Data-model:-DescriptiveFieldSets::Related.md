Data structure for descriptive related item metadata.

**Attributes:**
| name | expected value | cardinality | required? | controlled? | controlled value source | content standard | searchable? | editable via API? |
|----------|----------|----------|----------|----------|----------|----------|----------|----------|
| constituent | String | single |  |  |  |  | true | true |
| other_format | String | multiple |  |  |  |  | true | true |
| referenced_by | [DescriptiveFieldSets::ReferencedBy](https://github.com/boston-library/curator/wiki/Data-model:-DescriptiveFieldSets::ReferencedBy) | multiple |  |  |  |  | true | true |
| references_url | String | multiple |  |  |  | URL | true | true |
| review_url | String | multiple |  |  |  | URL | true | true |
