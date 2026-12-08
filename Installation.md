
## 7-Zip

This is an optional requirement as of KCC 6.1.0. You only need to install it if 1) are using Windows 10 (2017) or earlier, 2) need to use an older KCC version, 3) you are using metadata editor, or 4) you are using particular problematic files, usually rar or cbr.

### Windows 7-Zip

First install the `64-bit x64` version of 7z from https://www.7-zip.org/ or with command line:
```
winget install --id 7zip.7zip
```

KCC expects `7z` to be installed to the default location at `C:\Program Files\7-Zip\`.

### macOS 7-Zip/Unar
with [Homebrew](https://brew.sh/) installed
```
brew install p7zip
brew install unar
brew install sevenzip
```

`p7zip` is for KCC 7 and earlier.
`sevenzip` is for KCC 8+.
`unar` is for all versions.

If you don't want to use homebrew, you can install it manually following: https://www.youtube.com/watch?v=zZs2voIy9Bo

### Linux

Install `unrar` and `7z` and `bsdtar`

## KindleGen

### Windows / Mac

To use Kindle Previewer 4, released in Sept 2026, you must use KCC 11.3.0+.

Install [Kindle Previewer](https://kdp.amazon.com/en_US/help/topic/G202131170). KCC will automatically detect KindleGen from it.

An older version of KindleGen can be automatically detected from [Kindle Comic Creator (KC2)](https://kdp.amazon.com/en_US/how-to-publish-comics-graphic-novels) as backup in case you have issues or use a legacy OS like Windows 7 or macOS 10.14.

On Windows, KCC is very finicky with `exe` placement. If you still have issues, manually copy `kindlegen.exe` into the same folder as `KCC_*.exe`

You can find `kindlegen.exe` by:

1) Right click Kindle Previewer.
2) Open File Location.
3) Repeat last two steps if you don't see a `lib` folder.
4) Go to `lib/fc/bin` folder until you find `kindlegen.exe`
5) Copy `kindlegen.exe` next to `KCC.exe`

Video version (please subscribe): https://www.youtube.com/watch?v=u2DA2Y_Qrts

### Linux

Amazon no longer distributes a Linux `kindlegen` binary. However, one can be found archived online by searching for `kindlegen_linux_2.6_i386_v2_9.tar.gz`.

As of mid-2026 it is available [at `archive.org`](https://archive.org/download/kindlegen2.9).

The SHA-256 of that archive is `9828db5a2c8970d487ada2caa91a3b6403210d5d183a7e3849b1b206ff042296`, and the extracted `kindlegen` executable itself`s SHA-256 sum is `b8b0f0ab83e74070119066bf4f3c56267e5ee43d2c2bac7091bb447e9f461a69`, should you need to grab these from a less reputable source.

After extracting the archive, you can invoke `kcc` as:

    PATH=$PATH:/path/to/extracted/kindlegen/directory python3 kcc.py

Or otherwise arrange for the `kindlegen` executable to be in your `$PATH`.

#### Linux: Flatpak

If you installed `kcc` via [its Flatpak package](https://flathub.org/apps/io.github.ciromattia.kcc) you'll likewise need to download `kindlegen_linux_2.6_i386_v2_9.tar.gz`, but then move the extracted `kindlegen` executable to `~/.var/app/io.github.ciromattia.kcc/data/`.


```bash
$ sudo chmod a+x ~/.var/app/io.github.ciromattia.kcc/data/kindlegen
```
#### MOBI conversion gets stuck (`"No such file or directory"` error for .mobi files)

If you are using the Flatpak version, install [Flatseal](https://flathub.org/apps/com.github.tchx84.Flatseal), a tool for managing permissions of applications installed via Flatpak. Use it to grant KCC the `All system files` permission.

For **AppImage** place `kindlegen` in `/usr/local/bin` or `~/.local/bin`:


```bash
$ sudo chmod a+x /usr/local/bin/kindlegen
```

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
If you can't open the last beta, fix it with:  
- right click on kcc icon -> click `open` -> click `open on popup`  

##### M1/M2 arm64 version

KindleGen still runs under Rosetta.


### Linux

- flatpak : https://flathub.org/apps/details/io.github.ciromattia.kcc
- Docker: https://github.com/ciromattia/kcc/pkgs/container/kcc


On Debian based distributions these two commands should install all needed dependencies:

```bash
$ sudo apt-get install -y python3 python3-dev libpng-dev libjpeg-dev p7zip-full p7zip-rar unrar-free libgl1 python3-pyqt5 && \
    python -m pip install --upgrade pip && \
    python -m pip install --upgrade -r requirements.txt
```

##### Optional dependencies
- Qt platform integration plugin for Deepin Desktop Environment
```bash
$ sudo apt-get install qt5dxcb-plugin
```

### FLATPAK 

Install KCC from flathub: https://flathub.org/apps/details/io.github.ciromattia.kcc

After installation, download `kindlegen` and move the executable to `~/.var/app/io.github.ciromattia.kcc/data/`:


```bash
$ cp -R kindlegen ~/.var/app/io.github.ciromattia.kcc/data/ && sudo chmod a+x ~/.var/app/io.github.ciromattia.kcc/data/kindlegen
```

To use `kcc-c2e` or `kcc-c2p`, use this command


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

Install kindlegen in your working directory (the folder you're going to run KCC from) and get last docker image.

```bash
$ docker pull ghcr.io/ciromattia/kcc:latest
```

execute kcc-c2e
```bash
$ docker run --rm -v "$(pwd):/opt/kcc" ghcr.io/ciromattia/kcc:latest 
```

example
```bash
$ docker run --rm -v "$(pwd):/opt/kcc" ghcr.io/ciromattia/kcc:latest -p KPW5 ./1.cbz
```

execute kcc-c2p
```bash
$ docker run --rm -v "$(pwd):/opt/kcc" -e KCC_MODE=c2p ghcr.io/ciromattia/kcc:latest 
```

Regarding local paths, the Docker container will only have access to the current folder and subfolders from where you're running it from. If you need to run this for relative paths, it gets trickier but is certainly doable.

Kindlegen **must be accessible to the Docker container in its /opt/kcc/kindlegen folder**. You must also make your other path accessible in another folder. Here's one such example, if you want to convert `1.cbz` in your local `/path/to/sourcefiles` folder:

```bash
$ docker run --rm -v "/path/to/kindlegen:/opt/kcc/kindlegen" -v "/path/to/sourcefiles:/opt/kcc/files" ghcr.io/ciromattia/kcc:latest -p KPW5 files/1.cbz
```

where `/path/to/kindlegen` is the folder where you have Kindlegen in, and `/path/to/sourcefiles` is the path to the source files you're trying to convert. 

## INSTALL FROM SOURCE

Easiest to use [GitHub Desktop](https://desktop.github.com) to clone the KCC repo. From GitHub Desktop, click on `Repository` in the toolbar, then `Command Prompt` (Windows)/`Terminal` (Mac) to open a window in the KCC repo. 

Depending on your system [Python](https://www.python.org) may be called either `python` or `python3`.

We recommend using [virtual environments](https://docs.python.org/3/tutorial/venv.html) to manage dependencies.

If you want to edit the code, a good code editor is [VS Code](https://code.visualstudio.com).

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


