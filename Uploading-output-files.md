## Kindle

There are currently five methods to upload a ready file to Kindle. The book will work regardless of the chosen method.

#### Manual USB upload

Just drop MOBI to _Documents_ folder on your Kindle.
On newer Kindle models covers will **not** be displayed in library view unless cover cache was [[correctly updated|Automatic cover upload]].

#### [Calibre](http://calibre-ebook.com/)

Normal upload through Calibre works correctly. **Don't convert KCC output - Calibre will corrupt the file!**
On newer Kindle models covers will be displayed **only** if they are added to Calibre book record before upload.

#### [KindleButler](https://github.com/AcidWeb/KindleButler)

Both USB and SSH upload is working correctly. In both cases, covers will be displayed in library view on newer Kindle models.

#### Send to Kindle

As long MOBI is smaller than 50MB this method **should** work correctly. Book will be marked as _Personal_ and cover will be missing in library view. _Personal Document Archiving_ option needs to be disabled.

## Kobo

#### Manual USB upload

Upload it like a normal book.

#### [Calibre](http://calibre-ebook.com/)

Before adding output file to Calibre library change file extension from `.kepub.epub` to `.kepub`. After that change upload should work correctly ([more details](https://github.com/ciromattia/kcc/issues/184#issuecomment-173199127)).

## Other

Just use normal methods available for your device.