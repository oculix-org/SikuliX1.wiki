This information applies to SikuliX 1.1.4+ (builds #382+, snapshots from late 2019-09...+)

If you got here automatically, then you have tried to use one of the SikuliX OCR features and got an error telling you, that the library `libtesseract` is missing.

In the IDE it looks something like this:
```
[error] TextRecognizer: start: Tesseract library not found (libtesseract.dylib version 4.1.0)
[error] Save your work, correct the problem and restart the IDE!
[error] see: https://github.com/RaiMan/SikuliX1/wiki/macOS-Linux:-Support-libraries-for-Tess4J-Tesseract-4-OCR
[error] script [ testText ] stopped with error in line 2
[error] org.sikuli.script.SikuliXception ( org.sikuli.script.SikuliXception: fatal: TextRecognizer could not be initialized )
[error] --- Traceback --- error source first
line: module ( function ) statement 
2: main (  <module> )     TextOCR.start()
[error] --- Traceback --- end --------------
```

The reason behind: The native libraries of the Tesseract package are no longer bundled with SikuliX, but have to be installed on macOS and Linux by the SikuliX user himself.

***

**Tesseract for macOS**

***
The recommendation is to install [Homebrew](https://brew.sh) as package manager, which should not make any problems on recent macOS versions (tested with success on macOS 10.14).

Get the Tesseract installation by just running this in a Terminal window:

`brew install tesseract`

After successful installation of Tesseract run this in the terminal window:

`tesseract -v`

and you should get something like this:
```
tesseract 4.1.0
 leptonica-1.78.0
  libgif 5.1.4 : libjpeg 9c : libpng 1.6.37 : libtiff 4.0.10 : zlib 1.2.11 : libwebp 1.0.3 : libopenjp2 2.3.1
...
```
This might work as well with other package managers like MacPorts, Finch, ..., but is not tested.

***

**Tesseract for Linux**

***

You have to check, wether for your Linux flavour a package Tesseract is available, that installs the version 4.1.0 libraries, which are needed with the current latest SikuliX 1.1.4.

**The following applies to and is tested with Ubuntu 18.04**
