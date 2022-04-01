Represents a set of administrative properties for Institution, Collection, DigitalObject, and FileSet objects.

Attributes:
| name | expected value | cardinality | required? | controlled? | controlled value source | content standard | searchable? | editable via API? |
|----------|----------|----------|----------|----------|----------|----------|----------|----------|
| description_standard | String | single |  | true | [see code] |  |  | true |
| destination_site | String | multiple | true | true | VALID_DESTINATION_SITES |  |  | true |
| harvestable | Boolean | single |  |  |  |  |  | true |
| hosting_status | String | single | true | true | ["hosted", "harvested"] |  |  |  |
| flagged | String | single |  | true | VALID_FLAGGED_VALUES |  |  | true |
| oai_header_id | String | single |  | true | source OAI record |  |  |  |