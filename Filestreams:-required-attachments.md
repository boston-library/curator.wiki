In order to be considered `complete`, each filestream should have the following attachments:

**Audio**
```
:audio_access
:characterization
```

**Document**
```
any of:
[:document_access, :text_plain]
:image_thumbnail_300 (if :document_access exists)
:characterization
```

**Ereader**
```
any of:
[:ebook_access_epub, :ebook_access_mobi, :ebook_access_daisy]
:characterization
```

**Image**
```
:image_service 
:image_thumbnail_300 
:characterization
```

**Metadata**
```
any of:
[:metadata_ia, :metadata_ia_scan, :metadata_marc_xml, :metadata_mods, :metadata_oai]
```

**Text**
```
:text_plain
:characterization
```

**Video**
```
:video_access 
:characterization
```