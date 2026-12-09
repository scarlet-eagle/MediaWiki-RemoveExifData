# RemoveExifData

A MediaWiki extension that removes Exif data from images (except color profiles)
during the upload process.

Setting `$wgShowEXIF = false;` in LocalSettings.php will disable metadata
from being displayed in the File: page. However, the data still exists in
the image itself, and that's where this extension comes in.

## Installation

Requires MediaWiki 1.35 or higher.

Install the third-party tool [exiftool](https://exiftool.org/) on the OS and
ensure "exiftool" is a valid command. This can be installed on Linux with:
```
apt install libimage-exiftool-perl
```

Add the following to LocalSettings.php:

```php
wfLoadExtension( "RemoveExifData" );
```

## Notes
* You are not required to set `$wgShowEXIF = false;` to use this extension.
* Given that the metadata is removed after the image is uploaded, you
may still see the original metadata-tagged image for some time if you have
caching enabled.
* This extension will not remove any metadata from images already on your wiki. To do this, you can use exiftool as described below.

To remove metadata from a single file: <pre>exiftool -all= -overwrite_original /var/www/YOUR_SITE/wiki/images/a/bc/File_Containing_Metadata.jpg</pre>
To preserve only the color profiles in a single file: <pre>exiftool -all= -TagsFromFile @ -ColorSpaceTags -overwrite_original /var/www/YOUR_SITE/wiki/images/a/bc/File_Containing_Metadata.jpg</pre>
To remove metadata from all files: <pre>exiftool -r -all= -overwrite_original /var/www/YOUR_SITE/wiki/images/</pre>
Run <code>php maintenance/refreshImageMetadata.php</code> to update the metadata in the backend.
