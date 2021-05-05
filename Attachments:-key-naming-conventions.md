Naming conventions for `:key` property of `ActiveStorage::Attachment::Blob` objects.

Syntax:
```
[file set type pluralized*]/[ark_id]/[attachment type].[extension]
```

Examples:
```
images/commonwealth:9w032304k/image_primary.tif
images/commonwealth:a1b2c3d4e/image_thumbnail_300.jpg 
images/commonwealth:a1b2c3d4e/text_plain.txt
images/commonwealth:9w032304k/metadata_foxml.xml
metadata/commonwealth:f5g6h7i8j/image_thumbnail_300.jpg
ereaders/commonwealth:9k01m2n3o/metadata_foxml.xml
videos/commonwealth:sdfsdfsd/video_access_mp4.mp4
```

`*` (except 'metadata')