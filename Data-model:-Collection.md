Represents a collection of items contributed by a cultural heritage institution.

Attributes:
| name | expected value | cardinality | required? | controlled? | controlled value source | content standard | searchable? | editable via API? |
|----------|----------|----------|----------|----------|----------|----------|----------|----------|
| ark_id | String | single | true | true | ark-manager |  |  |  |
| name | String | single | true |  |  |  | true |  |
| abstract | String | single |  |  |  |  | true | true |
| administrative | [Metastreams::Administrative](https://github.com/boston-library/curator/wiki/Data-model:-Metastreams::Administrative) | single |  |  |  |  |  |  |
| workflow | [Metastreams::Workflow](https://github.com/boston-library/curator/wiki/Data-model:-Metastreams::Workflow) | single |  |  |  |  |  |  |
