Checks for the existence of the `Photoarchive` metadata and transforms it according to some rules. Then adds useful photo based links to metadata.

## Transform

If `PHOTO_LOCATION` is defined in Pelican settings then this is used as the base of the photoarchive url. It is used to 'modify' the root. If it's not defined then just assume it to be blank.

    url = {PHOTO_LOCATION}

If `Photoarchive` is left blank then a url is constructed from the `type`, `location` and `date` metadata items.

    url = {PHOTO_LOCATION}/rcc/caving/photo_archive/{type}s/{date YYY-MM-DD} - {location}/

If `Photoarchive` is defined then we just use whatever was written.

After tranformation this is stored in the article metadata as `archiveloc`.

## Make useful links

The archive location is used to construct the markup for the link to the photo archive that appears on most trip reports.

    <div class="photo-button-wrapper"><a class="photo-button" href='{archiveloc}'>Photos</a></div>

If `Mainimg` is defined in the metadata then this is assumed to be file name of an image in the photoarchive. It is used to construct the html mark up for the big main image on most trip reports.

    <div class='mainimg'><a href='{archiveloc}'><img src='{archiveloc}/{mainimg}'></a></div>

These are added to the dictionary `data` in metadata to be consumed by the [[metainserter|metainserter]] plugin.

## Other

The `Thumbr` and `Thumbl` metadata are used on the index page to get the little thumbnails on the article entry. They should be file names in the photoarchive. The markup for this is just constructed directly in the index template using the thumb file names and `archiveloc`. If `Photoarchive` is ommitted then `thumbr` and `thumbl` can be set to any image url.