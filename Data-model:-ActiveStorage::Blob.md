A single binary file, which is an `attachment` of a [Filestreams::FileSet](https://github.com/boston-library/curator/wiki/Data-model:-Filestreams::FileSet).

**Attributes:**
| name | expected value | cardinality | required? | controlled? | controlled value source | content standard | searchable? | editable via API? |
|----------|----------|----------|----------|----------|----------|----------|----------|----------|
| key | String | single | true |  |  |  |  |  |
| filename | String | single | true |  |  |  |  |  |
| content_type | String | single | true |  |  |  |  |  |
| metadata | String (serialized JSON) | single |  |  |  |  |  |  |
| service_name | String | single | true |  |  |  |  |  |
| byte_size | Integer | single | true |  |  |  |  |  |
| checksum | String | single | true |  |  |  |  |  |


**JSON Serialization:**

An example `image_primary` blob:
```json
{
  "key": "images/bpl-dev:hq37wb764/image_primary.tif",
  "filename": "39999085866570_001.tif",
  "content_type": "image/tiff",
  "metadata": {
    "ingest_filepath": "Digital_Services/BPLDC/_25_06/Batch_03/39999085866570/39999085866570_001.tif",
    "identified": true,
    "width": 7857,
    "height": 9199,
    "analyzed": true
  },
  "service_name": "primary",
  "byte_size": 216854916,
  "checksum": "57CMxv5BxhcICgs5g/D3WQ==",
  "created_at": "2026-09-22T16:32:40.812Z"
}
```
