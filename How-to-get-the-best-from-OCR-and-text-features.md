**This is for version 2.0.x and 2.1.x**

to be written ;-)

Just some notes for measures when default doesn't provide good results:

* Try legacy engine (OEM 0) together with tessdata from [here](https://github.com/tesseract-ocr/tessdata/raw/master/eng.traineddata)
* Use appropriate PSM. Especially 7/8/9 if you want to detect a single line/word/character.
* If text is very small (<= 8 px) or very big (> 30) give the OCR engine a hint using `setFontSize()` or `setUppercaseXHeight()`