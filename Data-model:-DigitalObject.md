Represents a work (photo, book, map, motion picture, etc.) from a collection contributed by a cultural heritage organization.

Attributes:
| name | expected value | cardinality | required? | controlled? | controlled value source | content standard | searchable? | editable via API? |
|----------|----------|----------|----------|----------|----------|----------|----------|----------|
| ark_id | String | single | true | true | ark-manager |  |  |  |
| administrative | [Metastreams::Administrative](https://github.com/boston-library/curator/wiki/Data-model:-Metastreams::Administrative) | single |  |  |  |  |  |  |
| descriptive | [Metastreams::Descriptive](https://github.com/boston-library/curator/wiki/Data-model:-Metastreams::Descriptive) | single |  |  |  |  |  |  |
| workflow | [Metastreams::Workflow](https://github.com/boston-library/curator/wiki/Data-model:-Metastreams::Workflow) | single |  |  |  |  |  |  |

**JSON Serialization:**
```json
{
  "digital_object": {
    "ark_id": "bpl-dev:9p290b01g",
    "admin_set": {
      "ark_id": "bpl-dev:ff3656270"
    },
    "is_member_of_collection": [
      {
        "ark_id": "bpl-dev:ff3656270"
      },
      {
        "ark_id": "bpl-dev:ff3656288"
      }
    ],
    "metastreams": {
      "administrative": {
        "description_standard": "amremm",
        "harvestable": true,
        "destination_site": [
          "commonwealth",
          "bpl"
        ],
        "hosting_status": "hosted"
      },
      "descriptive": {
        "abstract": "The first volume of a two-volume ferial psalter produced ca. 1495.",
        "digital_origin": "reformatted_digital",
        "origin_event": "production",
        "text_direction": "ltr",
        "resource_type_manuscript": true,
        "place_of_publication": "[Piacenza]",
        "publisher": "J. Hondius",
        "issuance": "monographic",
        "extent": "190 leaves : parchment, ill. ; 600 x 425 (425 x 300) mm.",
        "physical_location_department": "Rare Books Department",
        "physical_location_shelf_locator": "Box 27, Folder 3",
        "series": "Series value the first",
        "subseries": "Subseries value",
        "subsubseries": "Subsubseries value",
        "rights": "Copyright (c) Leslie Jones.",
        "access_restrictions": "Access to physical copy/copies by appointment only.",
        "toc": "1. fol. 1: blank. -- 2. fol. 1v-2: Slightly later additions: In fe[st]o s[ancto] p[ro] n[octurno].",
        "toc_url": "http://www.ojp.usdoj.gov/bjs/toc/cchrie98.htm",
        "title": {
          "primary": {
            "label": "Ferial psalter",
            "subtitle": "in Latin",
            "display": "primary",
            "usage": "primary",
            "supplied": true,
            "language": "eng",
            "part_number": "Vol. I"
          },
          "other": [
            {
              "label": "Qurʼan",
              "type": "uniform",
              "authority_code": "naf",
              "id_from_auth": "n79046204"
            },
            {
              "label": "Mormor",
              "usage": "primary",
              "language": "swe",
              "type": "translated"
            },
            {
              "label": "Systrarna",
              "usage": "primary",
              "language": "rus",
              "type": "translated"
            },
            {
              "label": "Oath of fyremen",
              "display": "Below map:",
              "supplied": true,
              "language": "eng",
              "type": "alternative"
            },
            {
              "label": "Circus Zmil Keogh",
              "language": "eng",
              "type": "translated"
            }
          ]
        },
        "note": [
          {
            "label": "Ms. codex."
          },
          {
            "label": "Secundo folio: ... sponse decus ...",
            "type": "physical description"
          }
        ],
        "cartographic": {
          "scale": [
            "Scale [ca. 1:31,000]",
            "Scale [ca. 1:90,000]"
          ],
          "projection": "modified Kegel projection"
        },
        "date": {
          "created": "1495~",
          "copyright": "1876"
        },
        "related": {
          "constituent": "Constituency",
          "other_format": [
            "Acetate"
          ],
          "references_url": [
            "http://hdl.loc.gov/umich.dli.moa/AGE3371"
          ],
          "review_url": [
            "http://hdl.loc.gov/umich.dli.moa/AGE3371"
          ],
          "referenced_by": [
            {
              "label": "Some Harvard link",
              "url": "http://nrs.harvard.edu/urn-3:HLS.Libr:law00030"
            },
            {
              "url": "http://abcd.efg"
            }
          ]
        },
        "publication": {
          "edition_name": "First edition"
        },
        "host_collections": [
          "Medieval and Early Renaissance Manuscripts (Collection of Distinction)",
          "Colonial and Revolutionary Boston"
        ],
        "physical_location": {
          "label": "Boston Public Library",
          "name_type": "corporate"
        },
        "license": {
          "label": "All rights reserved."
        },
        "resource_types": [
          {
            "label": "Text",
            "id_from_auth": "txt",
            "authority_code": "resourceTypes"
          },
          {
            "label": "Still image",
            "id_from_auth": "img",
            "authority_code": "resourceTypes"
          }
        ],
        "genres": [
          {
            "label": "Manuscripts",
            "id_from_auth": "tgm012286",
            "basic": true,
            "authority_code": "gmgpc"
          },
          {
            "label": "Etchings",
            "id_from_auth": "tgm003666",
            "authority_code": "gmgpc"
          },
        ],
        "languages": [
          {
            "label": "Latin",
            "id_from_auth": "lat",
            "authority_code": "iso639-2"
          },
          {
            "label": "Italian",
            "id_from_auth": "ita",
            "authority_code": "iso639-2"
          }
        ],
        "identifier": [
          {
            "label": "08_06_037108",
            "type": "local-accession"
          },
          {
            "label": "MS 3683",
            "type": "local-call",
            "invalid": true
          },
          {
            "label": "06_01_016691",
            "type": "local-filename"
          }
        ],
        "name_roles": [
          {
            "name": {
            "label": "Catholic Church",
            "id_from_auth": "n79041716",
            "affiliation": "Holy Roman Empire",
            "authority_code": "naf",
            "name_type": "corporate"
          },
            "role": {
              "label": "Creator",
              "id_from_auth": "cre",
              "authority_code": "marcrelator"
            }
          },
          {
            "name": {
              "label": "Matteo, da Milano, active 1492-1523",
              "id_from_auth": "no2003006654",
              "authority_code": "naf",
              "name_type": "personal"
            },
            "role": {
              "label": "Illuminator",
              "id_from_auth": "ilu",
              "authority_code": "marcrelator"
            }
          },
        ],
        "subject": {
          "dates": [
            "1800-02-25"
          ],
          "topics": [
            {
              "label": "Hurricanes",
              "id_from_auth": "tgm005229",
              "authority_code": "lctgm"
            },
            {
              "label": "Hurricane Maria, 2017",
              "id_from_auth": "sh2018001243",
              "authority_code": "lcsh"
            },
            {
              "label": "Health"
            },
          ],
          "names": [
            {
              "label": "Zorn, Anders, 1860-1920",
              "id_from_auth": "n80063107",
              "authority_code": "naf",
              "name_type": "personal"
            }
          ],
          "geos": [
            {
              "label": "Piacenza",
              "id_from_auth": "7004939",
              "area_type": "city",
              "coordinates": "45.016667,9.666667",
              "authority_code": "tgn"
            },
            {
              "label": "Lucy Vincent Beach",
              "id_from_auth": "4942742",
              "coordinates": "41.33845,-70.72669",
              "authority_code": "geonames"
            },
            {
              "label": "Asgard",
              "authority_code": "local"
            },
            {
              "bounding_box": "-87.6175 41.7725 -87.565 41.8025"
            },
            {
              "label": "Seine and Pont Neuf from Saint Gervais",
              "coordinates": "48.855289,2.354813"
            }
          ],
          "titles": [
            {
              "label": "Hawthorne, Nathaniel, 1804-1864. Passages from the American note-books of Nathaniel Hawthorne",
              "type": "uniform",
              "authority_code": "naf",
              "id_from_auth": "n2003052735"
            } 
          ]
        }
      },
      "workflow": {
        "publishing_state": "published",
        "processing_state": "complete",
        "ingest_origin": "AllSupportedMODS-TestForDev_DC3.xls"
      }
    }
  }
}
```