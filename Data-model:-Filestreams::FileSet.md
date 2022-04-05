Represents a group of related files that serve as a digital surrogate for a component of a work (photo, book, map, motion picture, etc.) from a collection contributed by a cultural heritage organization.

Attributes:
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
