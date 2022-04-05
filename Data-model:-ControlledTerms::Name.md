Data structure for descriptive name metadata.

**Attributes:**
| name | expected value | cardinality | required? | controlled? | controlled value source | content standard | searchable? | editable via API? |
|----------|----------|----------|----------|----------|----------|----------|----------|----------|
| label | String | single | true | true |  |  | true |  |
| id_from_auth | String | single |  | true | [LCNAF](http://id.loc.gov/authorities/names) |  |  |  |
| name_type | String | single | true | true | VALID_NAME_TYPES |  |  |  |
| affiliation | String | single |  |  |  |  |  |  |