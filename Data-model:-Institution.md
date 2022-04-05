Represents a cultural heritage organization that has contributed one or more collections.

**Attributes:**
| name | expected value | cardinality | required? | controlled? | controlled value source | content standard | searchable? | editable via API? |
|----------|----------|----------|----------|----------|----------|----------|----------|----------|
| ark_id | String | single | true | true | ark-manager |  |  |  |
| name | String | single | true |  |  |  | true |  |
| abstract | String | single |  |  |  |  | true | true |
| url | String | single |  |  |  | URL |  | true |
| location | [ControlledTerms::Geographic](https://github.com/boston-library/curator/wiki/Data-model:-ControlledTerms::Geographic) | single |  | |  |  | true | true |
| administrative | [Metastreams::Administrative](https://github.com/boston-library/curator/wiki/Data-model:-Metastreams::Administrative) | single |  |  |  |  |  |  |
| workflow | [Metastreams::Workflow](https://github.com/boston-library/curator/wiki/Data-model:-Metastreams::Workflow) | single |  |  |  |  |  |  |

**JSON Serialization:**
```json
{
  "institution": {
    "ark_id": "bpl-dev:123456789",
    "abstract": "Founded in 1848 ...",
    "name": "Boston Public Library",
    "url": "http://www.bpl.org/",
    "location": {
      "label": "Boston",
      "id_from_auth": "7013445",
      "coordinates": "42.34932,-71.07826",
      "authority_code": "tgn"
    },
    "metastreams": {
      "administrative": {
        "harvestable": true,
        "destination_site": [
          "commonwealth",
          "bpl",
          "nblmc"
        ],
        "hosting_status": "hosted"
      },
      "workflow": {
        "publishing_state": "published",
        "ingest_origin": "Spreadsheet-name-MODS.xlsx"
      }
    }
  }
}
```
