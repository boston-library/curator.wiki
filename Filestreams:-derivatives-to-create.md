A guide to the derivative files that should automatically be created and attached as part of the ingest process for each filestream type.

The derivative process **should check if the expected derivatives are already attached**, since in some cases _both a master and derivative file may be submitted on create_ (for example, in cases where a vendor provides derivatives, or derivatives are created manually via a separate process).

**Audio**

created with | derivatives
-------------|-------------
`:audio_master` | `[:audio_access, :characterization]`
`:audio_access` | `:characterization`
`:document_master` | `:document_access` 

***

**Document**

created with | derivatives
-------------|-------------
`:document_master` | `[:document_access, :characterization, :image_thumbnail_300]`
`:document_access` | `[:characterization, :image_thumbnail_300]`

***

**Ereader**

created with | derivatives
-------------|-------------
`:ebook_access_epub` | `[:characterization, :image_thumbnail_300]`

***

**Image**

Default:

created with | derivatives
-------------|-------------
`:image_master` | `[:image_service, :characterization, :image_thumbnail_300]`
`:image_service` | `[:characterization, :image_thumbnail_300]`
`:text_coordinates_master` | `[:text_coordinates_access, :text_plain]`

With OCR (aspirational; not yet implemented):

created with | derivatives
-------------|-------------
`:image_master` | `[:image_service, :characterization, :image_thumbnail_300, :text_coordinates_access, :text_plain]`
`:image_service` | `[:characterization, :image_thumbnail_300, :text_coordinates_access, :text_plain]`
`:text_coordinates_master` | `[:text_coordinates_access, :text_plain]`

***

**Metadata**

created with | derivatives
-------------|-------------
`:metadata_oai` | `:image_thumbnail_300`

***

**Text**

created with | derivatives
-------------|-------------
`:text_plain` | `:characterization`
`:text_coordinates_master` | `[:characterization, :text_plain]`

***

**Video**

created with | derivatives
-------------|-------------
`:video_master` | `[:video_access, :image_thumbnail_300, :characterization]`
`:video_access` | `[:image_thumbnail_300, :characterization]`
`:document_master` | `:document_access`