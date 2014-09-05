#### Why option to create MOBI is not available?
[KindleGen](http://www.amazon.com/gp/feature.html?docId=1000765211) is missing. Download it and place KindleGen.exe in KCC directory. On Linux/OS X place it in `/usr/local/bin`. You may need to restart KCC after adding KindleGen.

#### Kindle automatically zoom every corner of page. How I can disable that?
Panel View can be disabled directly on Kindle. There is no KCC option to do that. Additionally there is no way to disable automatic start of Panel View after opening the book.

#### Images inside file created by KCC don't look very well on my PC. Did I do something wrong?
No. KCC output is optimized for E-INK displays. They should look too dark and jagged on normal screens. 

#### On most of pages Panel View still show margins. How I can fix it?
It is caused by poor quality of source files. If margins are not cleaned properly - have shades or are grainy - then KCC margin autodetection will fail.

#### Some pages containing small images don't have Panel View. It is normal?
Yes. If _Stretch/Upscale_ option is off Panel View is trying to display image in its original size. So when original image is smaller than screen resolution then Panel View will be disabled.

#### What exactly I need to start Linux release?
You need the same dependencies which are needed to [run the sources](https://github.com/ciromattia/kcc/tree/master#for-running-from-source). Plus `kindlegen` binary in _/usr/local/bin_ if you planning to create MOBI files.

#### Linux version of KCC tells me that every source image is corrupted. How I can fix it?
It is caused by broken Pillow installation. Make sure it is compiled with JPEG and PNG support.

#### I can't find proper volume covers for my Manga. Any recommendations? 
[Yes.](http://manga.joentjuh.nl/)
