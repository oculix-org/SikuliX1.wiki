This information applies to SikuliX 1.1.4+ (builds #382+, snapshots from late 2019-09...+)

If you got here automatically, then you have tried to use one of the SikuliX OCR features and got an error telling you, that the library `libtesseract` is missing.

In the IDE it looks like this:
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
