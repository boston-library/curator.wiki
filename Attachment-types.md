A list of ActiveStorage attachment types and what files they represent.

Attachment type | Description | MIME | Fedora datastream equivalent
----------------|-------------|------|---------------------
`:audio_access` | audio file for streaming player | mp3 | n/a 
`:audio_master` | master audio file for preservaiton | wav | productionMaster (Bplmodels::AudioFile)
`:document_access` | PDF for view/download | pdf | accessPDF
`:document_master` | Word doc | doc, docx | productionMaster (Bplmodels::DocumentFile) 
`:ebook_access_epub` | ebook for download/access | epub | productionMaster (Bplmodels::EreaderFile)
`:ebook_access_mobi` | ebook for download/access | mobi | productionMaster (Bplmodels::EreaderFile)
`:ebook_access_daisy` | ebook for download/access | zip | productionMaster (Bplmodels::EreaderFile)
`:characterization` | technical file info (FITS output) | xml | characterization
`:image_access_800` | medium-size image for display | jpg | access800
`:image_georectified_master` | georectified master | tif | georectifiedMaster
`:image_master` | original image scan | tif | productionMaster (Bplmodels::ImageFile)
`:image_negative_master` | original 16-bit negative scan | tif | preProductionMaster
`:image_service` | JPEG 2000 for image server | jp2 | accessMaster
`:image_thumbnail_300` | thumbnail image for search results | jpg | thumbnail300
`:metadata_foxml` | export of Fedora object metadata | xml | n/a 
`:metadata_ia` | InternetArchive object metadata | xml | iaMeta 
`:metadata_ia_scan` | InternetArchive scan info | xml | scanData
`:metadata_marc_xml` | MARC XML record | xml | marcXML
`:metadata_mods` | MODS XML record | xml | descMetadata
`:metadata_oai` | harvested metadata record | xml | oaiMetadata
`:text_coordinates_access` | JSON text/coordinate data to support highlighting in book reader | json | djvuCoords 
`:text_coordinates_master` | standardized text/coordinate data (ALTO, DJVU) | xml | djvuXML
`:text_plain` | plain text transcript | txt | ocrMaster 
`:video_access` | video file for streaming player | mp4 | accessMaster (Bplmodels::VideoFile)
`:video_master` | original video file | mov | productionMaster (Bplmodels::VideoFile)