#### Why option to create MOBI is not available?
[KindleGen](http://www.amazon.com/gp/feature.html?docId=1000765211) is missing.
* **Windows** - Download it and place `kindlegen.exe` in KCC directory.
* **OS X** - Install it using [Brew](http://brew.sh/): `brew install homebrew/binary/kindlegen`.
* **Linux** - Download it and place `kindlegen` executable in `/usr/local/bin`.

#### Kindle automatically zoom every corner of page. How I can disable that?
Panel View can be disabled directly on Kindle. There is no KCC option to do that.

#### Images inside file created by KCC don't look very well on my PC. Did I do something wrong?
No. KCC output is optimized for E-Ink displays. They should look too dark and jagged on normal screens. 

#### On most of pages Panel View still show margins. How I can fix it?
It is caused by poor quality of source files. If margins are not cleaned properly - have shades or are grainy - then KCC margin autodetection will fail.

#### Some pages containing small images don't have Panel View. It is normal?
Yes. If _Stretch/Upscale_ option is off and original image is smaller than screen resolution then Panel View will be disabled.

#### What exactly I need to start Linux release?
You need the same dependencies which are needed to [run the sources](https://github.com/ciromattia/kcc#dependencies). Plus `kindlegen` binary in _/usr/local/bin_ if you planning to create MOBI files.

#### Why Kindle Fire family and Kindle for Android is not supported anymore?
There is no reason to convert content for non E-Ink Android devices. There are dozens of programs that allow to read comics/manga on them already. My personal recommendation: [Perfect Viewer](https://play.google.com/store/apps/details?id=com.rookiestudio.perfectviewer) ([Amazon App Store](http://www.amazon.com/RookieStudio-Perfect-Viewer/dp/B005XN0SGU/))