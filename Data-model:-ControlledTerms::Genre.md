Data structure for descriptive topical subject metadata. Values for "basic" genre in the database are pre-populated, provided by BPLDC_Authority API.

**Attributes:**
| name | expected value | cardinality | required? | controlled? | controlled value source | content standard | searchable? | editable via API? |
|----------|----------|----------|----------|----------|----------|----------|----------|----------|
| label | String | single | true | true (if from authority) | [genre authority source] |  | true |  |
| id_from_auth | String | single |  | true | [genre authority source] |  |  |  |
| basic | Boolean | single |  |  |  |  |  |  |
