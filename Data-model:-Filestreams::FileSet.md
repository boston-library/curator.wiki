Represents a group of related files that serve as a digital surrogate for a component of a work (photo, book, map, motion picture, etc.) from a collection contributed by a cultural heritage organization.

**Attributes:**
| name | expected value | cardinality | required? | controlled? | controlled value source | content standard | searchable? | editable via API? |
|----------|----------|----------|----------|----------|----------|----------|----------|----------|
| ark_id | String | single | true | true | ark-manager |  |  |  |
| file_name_base | String | single | true |  |  |  | true |  |
| position | Integer | single | true |  |  |  |  | true |
| page_label | String | single |  |  |  |  |  | true |
| page_type | String | single |  |  |  |  |  | true |
| hand_side | String | single |  | true | ["right", "left"] |  |  | true |
| administrative | [Metastreams::Administrative](https://github.com/boston-library/curator/wiki/Data-model:-Metastreams::Administrative) | single |  |  |  |  |  |  |
| workflow | [Metastreams::Workflow](https://github.com/boston-library/curator/wiki/Data-model:-Metastreams::Workflow) | single |  |  |  |  |  |  |

**JSON Serialization:**
```json
{
  "file_set": {
    "ark_id": "bpl-dev:v118rf182",
    "created_at": "2022-01-10T21:43:00.242Z",
    "updated_at": "2022-01-10T21:43:40.193Z",
    "file_name_base": "06_01_016691",
    "position": 0,
    "pagination": {
      "page_label": "1",
      "page_type": "TOC",
      "hand_side": "left"
    },
    "file_set_type": "image",
    "exemplary_image_of": [
      {
        "ark_id": "bpl-dev:9p290b01g"
      }
    ],
    "file_set_of": {
      "ark_id": "bpl-dev:9p290b01g"
    },
    "metastreams": {
      "administrative": {
        "harvestable": true,
        "destination_site": [
          "commonwealth"
        ],
        "hosting_status": "hosted"
      },
      "workflow": {
        "processing_state": "complete",
        "ingest_origin": "AllSupportedMODS-TestForDev_DC3.xls"
      }
    }
  }
}
```
