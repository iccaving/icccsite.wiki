The photos are a bit more complicated. To do this you will need at least SFTP access and be a bit linuxy.
* Make folder in appropriate location in photo_archive. e.g "/home/www/htdocs/rcc/caving/photo_archive/region/YYYY-MM-DD%20-%20Placename". Note: %20 is just a space character. Your sftp client can probably handle spaces.
* Upload photos to this folder.
* Run the thumb.sh script that is in photo_archive root from the directory with your new photos. This will generate the thumbnails and small images.
* Run the curator.sh script that is in photo_archive root from the directory with your new photos.
* In the relevant article, fill out the relevent metadata. (This can be done before making the folder/uploading photos, the links will just be dead until you do)
