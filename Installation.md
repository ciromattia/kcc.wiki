## 7-Zip

### Windows

First install 7z from https://www.7-zip.org/ or with command line:
```
winget install --id 7zip.7zip
```

### Mac
with [Homebrew](https://brew.sh/) installed
```
brew install p7zip
brew install unar
```

## Kindlegen

### Windows

Move `kindlegen.exe` into the same folder as `KCC*.exe` (probably your downloads folder).

It can be found in [Kindle Comic Creator](https://www.amazon.com/Kindle-Comic-Creator/b?ie=UTF8&node=23496309011) at `%LOCALAPPDATA%\Amazon\KC2\`

The absolute latest version of it is available in [Kindle Previewer](https://www.amazon.com/Kindle-Previewer/b?ie=UTF8&node=21381691011), but may hang when converting multiple comics in a row as of v3.72 so this version is not recommended. (no problem with version 3.71.1) It is located at `%LOCALAPPDATA%\Amazon\Kindle Previewer 3\lib\fc\bin\`

### Mac
Install [Kindle Previewer](https://www.amazon.com/Kindle-Previewer/b?ie=UTF8&node=21381691011) for the latest version of KindleGen.

An older version is available in [Kindle Comic Creator](https://www.amazon.com/Kindle-Comic-Creator/b?ie=UTF8&node=23496309011)

Alternatively, with [Homebrew](https://brew.sh/) installed,

```bash
brew install --cask kindle-comic-creator
```
### Linux
For [flatpak](https://flathub.org/apps/io.github.ciromattia.kcc) version, please put `kindlegen_linux_i386` in `~/.var/app/io.github.ciromattia.kcc/data/kindlegen`


## DOWNLOADS
You can find the latest binary at the following link:

- **https://github.com/ciromattia/kcc/releases**
- flatpak : https://flathub.org/apps/details/io.github.ciromattia.kcc
- Docker: https://github.com/ciromattia/kcc/pkgs/container/kcc

#### Windows installation 
If you are using `Windows 11` and it says "Search application in store?" when you open the `.exe` file,
try using `Windows 8` compatibility mode.

#### MacOS installation    
##### x86_64 version
see: KindleComicConverter_osx_*.dmg in **https://github.com/ciromattia/kcc/releases**   
If you can't open the last beta and the OS says it's damaged, fix it with:  
- right click on kcc icon -> click `open` -> click `open on popup`  
- or use `spctl --master-disable`. To re-enable it you just change it to this: `sudo spctl --master-enable`

to disable the quarantine popup:
```
xattr -d com.apple.quarantine /Applications/Kindle\ Comic\ Converter.app
xattr -d com.apple.quarantine -- /Applications/Kindle\ Comic\ Converter.app/Contents/Resources/7z
```

##### M1/M2 arm64 version

Building is not available in github on M1 arch.  
See this building method, to build it locally:  [[How to build M1|How to build M1]]

Or you could also have a look at this other project:
https://github.com/celogeek/go-comic-converter

### FLATPAK 
to use `kcc-c2e` or `kcc-c2p`, use this command


```bash
flatpak run --command=kcc-c2e io.github.ciromattia.kcc "$@"
```


### APPIMAGE
- install 7zip
  ```bash
  $ sudo apt-get install -y p7zip-full
  ```
- copy kindlegen into '/usr/local/bin' and grant execute permissions for MOBI conversion.
  ```bash
  $ sudo cp -R kindlegen /usr/local/bin && sudo chmod a+x /usr/local/bin/kindlegen 
  ```
- make appImage executable
    ```bash
    $ chmod a+x kindleComicConverter-latest-x86_64.AppImage
    ```
- run with backend x11 or it might not work with fedora
    ```bash
    $ GDK_BACKEND=x11 ./kindleComicConverter-latest-x86_64.AppImage
    ```


### DOCKER

install kindlegen in your working directory and get last docker image
```bash
$ docker pull ghcr.io/ciromattia/kcc:latest
```

execute kcc-c2e
```bash
$ docker run --rm -v "$(pwd):/app" ghcr.io/ciromattia/kcc:latest 
```

example
```bash
$ docker run --rm -v "$(pwd):/app" ghcr.io/ciromattia/kcc:latest -p KPW5 ./1.cbz
```

execute kcc-c2p
```bash
$ docker run --entrypoint /opt/kcc/kcc-c2p.py --rm -v "$(pwd):/app" ghcr.io/ciromattia/kcc:latest 
```


## INSTALL FROM SOURCE

Easiest to use [GitHub Desktop](https://desktop.github.com) to clone the KCC repo. From GitHub Desktop, open a Command Prompt (Windows)/Terminal (Mac) window in the repo. 

Depending on your system [Python](https://www.python.org) may be called either `python` or `python3`.

We recommend using [virtual environments](https://docs.python.org/3/tutorial/venv.html) to manage dependencies. (Optional: A code editor like [VS Code](https://code.visualstudio.com) will automatically re-activate virtual environments.)

### Windows

One time setup and running for the first time:
```
python -m venv venv
venv\Scripts\activate.bat
pip install -r requirements.txt
python kcc.py
```

Every time you close Command Prompt, you will need to re-activate the virtual environment and re-run:

```
venv\Scripts\activate.bat
python kcc.py
```

### Mac

You may have issues running the version on master on some Macs. If that happens, run this version instead: https://github.com/ciromattia/kcc/pull/523

One time setup and running for the first time:
```
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python kcc.py
```

Every time you close Terminal, you will need to reactivate the virtual environment and re-run:

```
source venv/bin/activate
python kcc.py
```

### Linux

_Originally posted by @hhtien1408 in https://github.com/ciromattia/kcc/issues/438#issuecomment-1281159452_

```bash
$ git clone https://github.com/ciromattia/kcc.git
```
On Debian based distributions these two commands should install all needed dependencies:
```bash
$ sudo apt-get install python3 python3-dev python3-pip libpng-dev libjpeg-dev p7zip-full python3-pyqt5
```
Then install the necessary packages. You can do it by running the following command. The requirements.txt file is inside this repository, you will see it when you clone the repo.

```bash
$ pip3 install -r 'requirements.txt' 
```

This should install the required packages. You can check the version by running

```bash
$ pip3 freeze
```

If the packages are in the wrong version, you can try to upgrade them by running

```bash
$ pip3 install --upgrade name_of_the_package
```

Download kindlegen.

```bash
$ wget https://archive.org/download/kindlegen_linux_2_6_i386_v2_9/kindlegen_linux_2.6_i386_v2_9.tar.gz | tar xvzf kindlegen
```
Copy kindlegen into '/usr/local/bin' and grant execute permissions for MOBI conversion.

```bash
$ sudo cp -R '/home/user/Desktop/kindlegen' '/usr/local/bin'

$ sudo chmod +rwx '/usr/local/bin/kindlegen' 
```


Run python file for KCC GUI
```bash
$ python3 kcc.py
```

If everything goes well, you now should be able to use it. 

Create destop file in '~/.local/share/applications' with codes:

```
#!/usr/bin/env xdg-open

[Desktop Entry]
Type=Application
Name=Kindle Comic Converter
Icon=kcc
Exec=python3 '/home/user/kcc/kcc.py'
Terminal=false
StartupWMClass=kcc
Name[en_US]=Kindle Comic Converter
```

Copy icon file into '/home/user/.local/share/icons'

```bash
$ sudo cp -R 'icons/comic2ebook.png' '/home/user/.local/share/icons'
```


