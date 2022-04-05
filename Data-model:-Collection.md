Represents a collection of items contributed by a cultural heritage institution.

Attributes:
| name | expected value | cardinality | required? | controlled? | controlled value source | content standard | searchable? | editable via API? |
|----------|----------|----------|----------|----------|----------|----------|----------|----------|
| ark_id | String | single | true | true | ark-manager |  |  |  |
| name | String | single | true |  |  |  | true |  |
| abstract | String | single |  |  |  |  | true | true |
| administrative | [Metastreams::Administrative](https://github.com/boston-library/curator/wiki/Data-model:-Metastreams::Administrative) | single |  |  |  |  |  |  |
| workflow | [Metastreams::Workflow](https://github.com/boston-library/curator/wiki/Data-model:-Metastreams::Workflow) | single |  |  |  |  |  |  |

**JSON Serialization:**
```json
{
  "collection": {
    "ark_id": "bpl-dev:ff3656270",
    "name": "Test Collection",
    "abstract": "Lorem ipsum ...",
    "institution": {
      "ark_id": "bpl-dev:4q77fr32b"
    },
    "metastreams": {
      "administrative": {
        "harvestable": true,
        "destination_site": [
          "commonwealth",
          "bpl"
        ],
        "hosting_status": "hosted"
      },
      "workflow": {
        "publishing_state": "published",
        "ingest_origin": "AllSupportedMODS-TestForDev_DC3.xls"
      }
    }
  }
}
```