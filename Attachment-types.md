A list of ActiveStorage attachment types and what files they represent.

Attachment type | Description | MIME | Fedora datastream equivalent | bucket
----------------|-------------|------|------------------------------|-------
`:audio_access` | audio file for streaming player | mp3 | n/a | derivatives
`:audio_primary` | original audio file for preservation | wav | productionMaster (Bplmodels::AudioFile) | primary
`:document_access` | PDF for view/download | pdf | accessPDF | derivatives
`:document_primary` | Word doc | doc, docx | productionMaster (Bplmodels::DocumentFile) | primary
`:ebook_access_epub` | ebook for download/access | epub | productionMaster (Bplmodels::EreaderFile) | derivatives
`:ebook_access_mobi` | ebook for download/access | mobi | productionMaster (Bplmodels::EreaderFile) | derivatives
`:ebook_access_daisy` | ebook for download/access | zip | productionMaster (Bplmodels::EreaderFile) | derivatives
`:characterization` | technical file info (FITS output) | xml | characterization | derivatives
`:image_access_800` | medium-size image for display | jpg | access800 | derivatives
`:image_georectified_primary` | georectified original | tif | georectifiedMaster | derivatives
`:image_primary` | original image scan | tif | productionMaster (Bplmodels::ImageFile) | primary
`:image_negative_primary` | original 16-bit negative scan | tif | preProductionNegativeMaster | primary
`:image_service` | JPEG 2000 for image server | jp2 | accessMaster | derivatives
`:image_thumbnail_300` | thumbnail image for search results | jpg, png | thumbnail300 | derivatives
`:metadata_foxml` | export of Fedora object metadata | xml | n/a | primary
`:metadata_ia` | InternetArchive object metadata | xml | iaMeta | primary 
`:metadata_ia_scan` | InternetArchive scan info | xml | scanData | primary
`:metadata_marc_xml` | MARC XML record | xml | marcXML | primary
`:metadata_mods` | MODS XML record | xml | descMetadata | primary
`:metadata_oai` | harvested metadata record | xml | oaiMetadata | primary
`:text_coordinates_access` | JSON text/coordinate data to support highlighting in book reader | json | djvuCoords | derivatives
`:text_coordinates_primary` | standardized text/coordinate data (ALTO, DJVU) | xml | djvuXML | primary
`:text_plain` | plain text transcript | txt | ocrMaster | derivatives
`:video_access_mp4` | video file for streaming player | mp4 | accessMaster (Bplmodels::VideoFile) | derivatives
`:video_access_webm` | video file for streaming player | webm | n/a | derivatives
`:video_primary` | original video file | mov | productionMaster (Bplmodels::VideoFile) | primary