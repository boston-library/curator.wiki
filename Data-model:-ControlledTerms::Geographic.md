Data structure for descriptive geographic metadata.

**Attributes:**
| name | expected value | cardinality | required? | controlled? | controlled value source | content standard | searchable? | editable via API? |
|----------|----------|----------|----------|----------|----------|----------|----------|----------|
| label | String | single | true | true (if from authority) | [TGN](http://www.getty.edu/research/tools/vocabularies/tgn/), [GeoNames](http://www.geonames.org/), [LCNAF](http://id.loc.gov/authorities/names) |  | true |  |
| id_from_auth | String | single |  | true (if from authority) | [TGN](http://www.getty.edu/research/tools/vocabularies/tgn/), [GeoNames](http://www.geonames.org/), [LCNAF](http://id.loc.gov/authorities/names) |  |  |  |
| area_type | String | single |  |  |  |  |  |  |
| coordinates | String | single |  | true (if from authority) | [TGN](http://www.getty.edu/research/tools/vocabularies/tgn/), [GeoNames](http://www.geonames.org/) | `lat,lon` |  |  |
| bounding_box | String | single |  | true (if from authority) | [TGN](http://www.getty.edu/research/tools/vocabularies/tgn/), [GeoNames](http://www.geonames.org/) | `minX minY maxX maxY` |  |  |