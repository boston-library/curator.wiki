Represents a group of related files that serve as a digital surrogate for a component of a work (photo, book, map, motion picture, etc.) from a collection contributed by a cultural heritage organization.

**Attributes:**
| name | expected value | cardinality | required? | controlled? | controlled value source | content standard | searchable? | editable via API? |
|----------|----------|----------|----------|----------|----------|----------|----------|----------|
| title | [DescriptiveFieldSets::TitleSet](https://github.com/boston-library/curator/wiki/Data-model:-DescriptiveFieldSets::TitleSet) | single |  |  |  |  | true | true |
| identifier | [DescriptiveFieldSets::Identifier](https://github.com/boston-library/curator/wiki/Data-model:-DescriptiveFieldSets::Identifier) | multiple |  |  |  |  | true | true |
| name_roles | [Mappings::DescNameRole](https://github.com/boston-library/curator/wiki/Data-model:-Mappings::DescNameRole) | multiple |  |  |  |  | true | true |
| resource_types | [ControlledTerms::ResourceType](https://github.com/boston-library/curator/wiki/Data-model:-ControlledTerms::ResourceType) | multiple |  | true |  |  | true | true |
| resource_type_manuscript | Boolean | single |  |  |  |  |  | true |
| genre | [ControlledTerms::Genre](https://github.com/boston-library/curator/wiki/Data-model:-ControlledTerms::Genre) | multiple |  |  |  |  | true | true |
| digital_origin | String | single |  | true | ['born_digital', 'reformatted_digital', 'digitized_microfilm', 'digitized_other_analog'] |  |  | true |
| origin_event | String | single |  | true | ["production", "publication", "distribution", "manufacture"] |  |  | true |
| place_of_publication | String | single |  |  |  |  | true | true |
| publisher | String | single |  |  |  |  | true | true |
| issuance | String | single |  |  |  |  | true | true |
| frequency | String| single |  | true | [Publication Frequencies](http://id.loc.gov/vocabulary/frequencies) |  | true | true |
| date | [DescriptiveFieldSets::Date](https://github.com/boston-library/curator/wiki/Data-model:-DescriptiveFieldSets::Date) | single |  |  |  |  | true | true |
| publication | [DescriptiveFieldSets::Publication](https://github.com/boston-library/curator/wiki/Data-model:-DescriptiveFieldSets::Publication) | single |  |  |  |  | true | true |
| languages | [ControlledTerms::Language](https://github.com/boston-library/curator/wiki/Data-model:-ControlledTerms::Language) | multiple |  |  |  |  | true | true |
| note | [DescriptiveFieldSets::Note](https://github.com/boston-library/curator/wiki/Data-model:-DescriptiveFieldSets::Note) | multiple |  |  |  |  | true | true |
| extent | String | single |  |  |  |  | true | true |
| text_direction | String | single |  | true | ["ltr", "rtl"] |  | true | true |
| abstract | String | single |  |  |  |  | true | true |
| toc | String | single |  |  |  |  | true | true |
| toc_url | String | single |  |  |  | URL | true | true |
| subject_topics | [ControlledTerms::Subject](https://github.com/boston-library/curator/wiki/Data-model:-ControlledTerms::Subject) | multiple |  |  |  |  | true | true |
| subject_names | [ControlledTerms::Name](https://github.com/boston-library/curator/wiki/Data-model:-ControlledTerms::Name) | multiple |  |  |  |  | true | true |
| subject_geos | [ControlledTerms::Geographic](https://github.com/boston-library/curator/wiki/Data-model:-ControlledTerms::Geographic) | multiple |  |  |  |  | true | true |
| subject_other | [DescriptiveFieldSets::Subject](https://github.com/boston-library/curator/wiki/Data-model:-DescriptiveFieldSets::Subject) | single |  |  |  |  | true | true |
| cartographic | [DescriptiveFieldSets::Cartographic](https://github.com/boston-library/curator/wiki/Data-model:-DescriptiveFieldSets::Cartographic) | single |  |  |  |  | true | true |
| host_collections | [Mappings::HostCollection](https://github.com/boston-library/curator/wiki/Data-model:-Mappings::HostCollection) | multiple |  |  |  |  | true | true |
| series | String | single |  |  |  |  | true | true |
| subseries | String | single |  |  |  |  | true | true |
| subsubseries | String | single |  |  |  |  | true | true |
| subsubsubseries | String | single |  |  |  |  | true | true |
| physical_location | [ControlledTerms::Name](https://github.com/boston-library/curator/wiki/Data-model:-ControlledTerms::Name) | single |  |  |  |  | true | true |
| physical_location_department | String | single |  |  |  |  | true | true |
| physical_location_shelf_locator | String | single |  |  |  |  | true | true |
| related | [DescriptiveFieldSets::Related](https://github.com/boston-library/curator/wiki/Data-model:-DescriptiveFieldSets::Related) | single |  |  |  |  | true | true |
| rights | String | single |  |  |  |  |  | true |
| access_restrictions | String | single |  |  |  |  |  | true |
| license | [ControlledTerms::License](https://github.com/boston-library/curator/wiki/Data-model:-ControlledTerms::License) | single |  |  |  |  |  | true |
| rights_statement | [ControlledTerms::RightsStatement](https://github.com/boston-library/curator/wiki/Data-model:-ControlledTerms::RightsStatement) | single |  |  |  |  |  | true |

