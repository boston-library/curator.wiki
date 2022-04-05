Data structure for descriptive subject metadata for titles, dates, and temporal values.

**Attributes:**
| name | expected value | cardinality | required? | controlled? | controlled value source | content standard | searchable? | editable via API? |
|----------|----------|----------|----------|----------|----------|----------|----------|----------|
| titles | [DescriptiveFieldSets::Title](https://github.com/boston-library/curator/wiki/Data-model:-DescriptiveFieldSets::Title) | multiple |  |  |  |  | true | true |
| temporals | String | multiple |  |  |  |  | true | true |
| dates | String | multiple |  |  |  | [EDTF](https://www.loc.gov/standards/datetime/) | true | true |
