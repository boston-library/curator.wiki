Data structure for title metadata.

**Attributes:**
| name | expected value | cardinality | required? | controlled? | controlled value source | content standard | searchable? | editable via API? |
|----------|----------|----------|----------|----------|----------|----------|----------|----------|
| label | String | single | true |  |  |  | true | true |
| subtitle | String | single |  |  |  |  | true | true |
| display | String | single |  | true | ["primary"] |  | true | true |
| display_label | String | single |  |  |  |  | true | true |
| usage | String | single |  | true | ["primary"] |  | true | true |
| supplied | Boolean | single |  | true | [true] |  | true | true |
| language | String | single |  | true | [ISO639-2 Languages](http://id.loc.gov/vocabulary/iso639-2) | 3-letter code | true | true |
| type | String | single |  | true | ["alternative", "translated", "uniform", "abbreviated"] |  | true | true |
| authority_code | String | single |  |  |  |  | true | true |
| id_from_auth | String | single |  | true | [LCNAF](http://id.loc.gov/authorities/names) | id | true | true |
| part_number | String | single |  |  |  |  | true | true |
| part_name | String | single |  |  |  |  | true | true |