Represents a group of related files that serve as a digital surrogate for a component of a work (photo, book, map, motion picture, etc.) from a collection contributed by a cultural heritage organization.

Attributes:
| name | expected value | cardinality | required? | controlled? | controlled value source | content standard | searchable? | editable via API? |
|----------|----------|----------|----------|----------|----------|----------|----------|----------|
| title | DescriptiveFieldSets::TitleSet | single |  |  |  |  | true | true |
| identifier | DescriptiveFieldSets::Identifier | multiple |  |  |  |  | true | true |
| name_roles | Mappings::DescNameRole | multiple |  |  |  |  | true | true |
| resource_types | ControlledTerms::ResourceType | multiple |  | true |  |  | true | true |
| resource_type_manuscript | Boolean | single |  |  |  |  |  | true |
| genre | ControlledTerms::Genre | multiple |  |  |  |  | true | true |
| digital_origin | String | single |  | true | ['born_digital', 'reformatted_digital', 'digitized_microfilm', 'digitized_other_analog'] |  |  | true |
| origin_event | String | single |  | true | ["production", "publication", "distribution", "manufacture"] |  |  | true |
| place_of_publication | String | single |  |  |  |  | true | true |
| publisher | String | single |  |  |  |  | true | true |
| issuance | String | single |  |  |  |  | true | true |
| frequency | String| single |  | true | [Publication Frequencies](http://id.loc.gov/vocabulary/frequencies) |  | true | true |
| date | DescriptiveFieldSets::Date | single |  |  |  |  | true | true |
| publication | DescriptiveFieldSets::Publication | single |  |  |  |  | true | true |
| languages | ControlledTerms::Language | multiple |  |  |  |  | true | true |
| note | DescriptiveFieldSets::Note | multiple |  |  |  |  | true | true |
| extent | String | single |  |  |  |  | true | true |
| text_direction | String | single |  | true | ["ltr", "rtl"] |  | true | true |
| abstract | String | single |  |  |  |  | true | true |
| toc | String | single |  |  |  |  | true | true |
| toc_url | String | single |  |  |  | URL | true | true |
| subject_topics | ControlledTerms::Subject | multiple |  |  |  |  | true | true |
| subject_names | ControlledTerms::Name | multiple |  |  |  |  | true | true |
| subject_geos | ControlledTerms::Geographic | multiple |  |  |  |  | true | true |
| subject_other | DescriptiveFieldSets::Subject | single |  |  |  |  | true | true |
| cartographic | DescriptiveFieldSets::Cartographic | single |  |  |  |  | true | true |
| host_collections | Mappings::HostCollection | multiple |  |  |  |  | true | true |
| series | String | single |  |  |  |  | true | true |
| subseries | String | single |  |  |  |  | true | true |
| subsubseries | String | single |  |  |  |  | true | true |
| subsubsubseries | String | single |  |  |  |  | true | true |
| physical_location | ControlledTerms::Name | single |  |  |  |  | true | true |
| related | DescriptiveFieldSets::Related | single |  |  |  |  | true | true |
| rights | String | single |  |  |  |  |  | true |
| access_restrictions | String | single |  |  |  |  |  | true |
| license | ControlledTerms::License | single |  |  |  |  |  | true |
| rights_statement | ControlledTerms::RightsStatement | single |  |  |  |  |  | true |

