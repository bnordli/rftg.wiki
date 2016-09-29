# Extras

## Patch server

If you want to play online using the new message system, or playing the drafting variant (introduced in 0.8.1n), you need to build and install your own server. This can only be done on Unix-like systems with access to mysql. You can include the server in the build by running './configure --enable-server'.

[This](../blob/master/sql/server-schema.sql) is a list of sample SQL statements needed in order to setup the database.

## XSLT style sheets

* [This](https://dl.dropboxusercontent.com/u/7379896/rftg/rftg-html.xsl) is a sample XSLT style sheet which transforms an exported [XML](https://dl.dropboxusercontent.com/u/7379896/rftg/pbf13.xml) game to [HTML](https://dl.dropboxusercontent.com/u/7379896/rftg/pbf13a.xml) (with card images).
* And [this](https://dl.dropboxusercontent.com/u/7379896/rftg/rftg-bgg.xsl) is a sample XSLT style sheet which transforms games to [BGG format](https://dl.dropboxusercontent.com/u/7379896/rftg/pbf13b.xml).

## Older UI libraries (for Windows)

If you want to drastically speed up loading, download older versions of these two libraries and copy them to your installation folder:

* [libgdk_pixbuf-2.0-0.dll](https://dl.dropboxusercontent.com/u/7379896/rftg/libgdk_pixbuf-2.0-0.dll) (version 2.16.5)
* [libpng12-0.dll](https://dl.dropboxusercontent.com/u/7379896/rftg/libpng12-0.dll)
