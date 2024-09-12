# Text recognition (OCR)

## Technology

The first complete OCR was done in July 2017 using Tesseract 4.0.0-alpha.20170703
(see [results](https://digi.bib.uni-mannheim.de/periodika/reichsanzeiger/ocr/film/tesseract-4.0.0-alpha.20170703/)).
That version supports text recognition by a neural network (LSTM),
but does not use it for Fraktur, so our text recognition was based
on a Tesseract 3 training model.

New LSTM models which also support Fraktur were provided in August 2017
and are very promising
(see [results](https://digi.bib.uni-mannheim.de/periodika/reichsanzeiger/ocr/film/tesseract-4.0.0-alpha.20170801/)),
so the next text recognition will use LSTM.

This next recognition was started in December 2018 with Tesseract 4.0.0, see the preliminary
[results](https://ub-backup.bib.uni-mannheim.de/tesseract-4.0.0-20181201/).

In DFG funded projects improved text recognition models were trained for Tesseract and kraken.
These models were used for the latest experimental and production OCR runs.
 
## Text recognition with OCR-D

OCR-D technology was tested with one of the very latest models from UB Mannheim
[german_print_20.traineddata](https://ub-backup.bib.uni-mannheim.de/~stweil/tesstrain/tesseract/german_print/20240103/tessdata_fast/german_print_20.traineddata) (2024/01).

### Minimal OCR-D workflow

```
# Create a local workspace with all best resolution images for a newspaper issue (here: 1900-01-02).
ocrd workspace clone -a -q DEFAULT https://digi.bib.uni-mannheim.de/periodika/fileadmin/data/DeutReunP_856399094_19000102/DeutReunP_856399094_19000102.xml

# Run segmentation and OCR and produce ALTO files which are required for the presentation.
time ocrd-tesserocr-recognize -I DEFAULT -O PAGE_GERMAN_PRINT -P segmentation_level region -P textequiv_level word -P find_tables true -P model german_print

# Convert the PAGE XML output from the previous step into ALTO XML files.
# time ocrd-fileformat-transform -I PAGE_GERMAN_PRINT -O ALTO_GERMAN_PRINT -P from-to "page alto"
time ocrd-fileformat-transform -I PAGE_GERMAN_PRINT -O ALTO_GERMAN_PRINT -P from-to "page alto" -P script-args '--no-check-border'
```

While the initial step of getting the page images only takes a few seconds, the text recognition takes much time, here about 27 minutes for 52 pages. The total computation time is 2776 seconds or 46:16 minutes:
```
1881.76user 894.55system 27:15.93elapsed 169%CPU (0avgtext+0avgdata 3936800maxresident)k
984inputs+238656outputs (81major+12623008minor)pagefaults 0swaps
```

The final step [failed with an error](https://github.com/OCR-D/ocrd_fileformat/issues/59) and no ALTO XML files were produced.
This could be fixed by adding a parameter `-P script-args '--no-check-border'`. The duration is about 1 minute for all pages, but it takes a surprisingly high total computation time of 15:15 minutes.

## Minimal Tesseract workflow

```
# Run segmentation and OCR and produce ALTO and text files.
for image in *.jpg; do echo tesseract $image ocr/${image/.jpg/} -l german_print alto txt; done 
```

Duration and total computation time are equal, namely 1188 seconds or 19:48 minutes:
```
1182.77user 4.75system 19:47.59elapsed 99%CPU (0avgtext+0avgdata 473152maxresident)k
0inputs+43776outputs (0major+1506053minor)pagefaults 0swaps
```

The similar processing in OCR-D required 2776 seconds total computation time which is 234 % of the Tesseract time.
So OCR-D requires more than twice as long as Tesseract even with its fastest processing.

## Known OCR and scan problems

- High contrast [142-9550/0471](https://digi.bib.uni-mannheim.de/viewer/reichsanzeiger/film/142-9550/0471.jp2) ([ocr](https://digi.bib.uni-mannheim.de/periodika/reichsanzeiger/ocr/film/tesseract-4.0.0-alpha.20170703/142-9550/0471.hocr), [best ocr](https://ub-backup.bib.uni-mannheim.de/~stweil/tesseract-4.0.0-alpha.20170915-13-g88336/142-9550/0471.hocr)), left side very light, right side light / dark.

- Translucent [005-7924/0223](https://digi.bib.uni-mannheim.de/viewer/reichsanzeiger/film/005-7924/0223.jp2) ([ocr](https://digi.bib.uni-mannheim.de/periodika/reichsanzeiger/ocr/film/tesseract-4.0.0-alpha.20170703/005-7924/0223.hocr), [best ocr](https://ub-backup.bib.uni-mannheim.de/~stweil/tesseract-4.0.0-alpha.20170915-13-g88336/005-7924/0223.hocr)). Such scans need very much time with Tesseract, and Tesseract reports many diacritics. Those scans result in very bad OCR results, typically with long sequences of 11111.

- Skewed scans with different angles for left and right side [056-9937/0014](https://digi.bib.uni-mannheim.de/viewer/reichsanzeiger/film/056-9937/0014.jp2), [072-7991/0011](https://digi.bib.uni-mannheim.de/viewer/reichsanzeiger/film/072-7991/0011.jp2) ([ocr](https://digi.bib.uni-mannheim.de/periodika/reichsanzeiger/ocr/film/tesseract-4.0.0-alpha.20170703/072-7991/0011.hocr), [best ocr](https://ub-backup.bib.uni-mannheim.de/~stweil/tesseract-4.0.0-alpha.20170915-13-g88336/072-7991/0011.hocr)). Those scans result in very bad OCR results, typically with long sequences of 11111.

- Unsharp scans [037-9918/0108](https://digi.bib.uni-mannheim.de/viewer/reichsanzeiger/film/037-9918/0108.jp2) ([ocr](https://digi.bib.uni-mannheim.de/periodika/reichsanzeiger/ocr/film/tesseract-4.0.0-alpha.20170703/037-9918/0108.hocr)).

- Light scans with low contrast [118-9526/0485](https://digi.bib.uni-mannheim.de/viewer/reichsanzeiger/film/118-9526/0485.jp2) ([ocr](https://digi.bib.uni-mannheim.de/periodika/reichsanzeiger/ocr/film/tesseract-4.0.0-alpha.20170703/118-9526/0485.hocr)).

## OCR problems with Tesseract

### Wrong post OCR

Tesseract uses a dictionary. This leads to funny unwanted
results, because it "detects" words like
[_computer_](https://ub-backup.bib.uni-mannheim.de/cgi-bin/omega?P=computer),
[_Google_](http://ub-backup.bib.uni-mannheim.de:8080/search/?q=Google) or
[_Internet_](https://ub-backup.bib.uni-mannheim.de/cgi-bin/omega?P=internet)
which did definitely not exist before 1945.

The dictionary also contains lots of confusions (B / ß, ii / ü).
In addition, several characters were not trained and cannot be
recognized therefore, notably the paragraph and tilde characters.

### OCR of double pages

- Wrong page separation (OCR does not respect page boundaries) [004-8445/0036](https://digi.bib.uni-mannheim.de/viewer/reichsanzeiger/film/004-8445/0036.jp2) ([ocr](https://digi.bib.uni-mannheim.de/periodika/reichsanzeiger/ocr/film/tesseract-4.0.0-alpha.20170801/004-8445/0036.hocr)), see wrong text _Rudolf Lantzsch in München_.

### OCR of tables

- Extremely high resource needs for Tesseract OCR [030-8471/0651](https://digi.bib.uni-mannheim.de/viewer/reichsanzeiger/film/030-8471/0651.jp2) ([ocr](https://digi.bib.uni-mannheim.de/periodika/reichsanzeiger/ocr/film/tesseract-4.0.0-alpha.20170703/030-8471/0651.hocr), [best ocr](https://ub-backup.bib.uni-mannheim.de/~stweil/tesseract-4.0.0-alpha.20170915-13-g88336/030-8471/0651.hocr)), double page with large tables takes about 2600 s.

- Wrong table decomposition (OCR does not respect table columns) [167-9449/0015](https://digi.bib.uni-mannheim.de/viewer/reichsanzeiger/film/167-9449/0015.jp2) ([ocr](https://digi.bib.uni-mannheim.de/periodika/reichsanzeiger/ocr/film/tesseract-4.0.0-alpha.20170703/167-9449/0015.hocr), [best ocr](https://ub-backup.bib.uni-mannheim.de/~stweil/tesseract-4.0.0-alpha.20170915-13-g88336/167-9449/0015.hocr)), see wrong text _Gebiet des Generalgouvernements Türkei_.

### Layout recognition

- Column separation failed [022-9903/0526](https://digi.bib.uni-mannheim.de/viewer/reichsanzeiger/film/022-9903/0526.jp2).

## Accuracy

| image | CER (1) |  WER (1) | CER (2) | WER (2) | CER (3) |
| ---   | ---     | ---      | ---     | ---     | ---     |
| [1819-03-30 p. 1](https://digi.bib.uni-mannheim.de/viewer/reichsanzeiger/film/001-9882/0068.jp2)|9.7 %|25.0 %|4.4 %|14.3 %|
| [1881-02-01 p. 3](https://digi.bib.uni-mannheim.de/viewer/reichsanzeiger/film/042-7961/0099.jp2)|unusable|unusable|3.8 %|16.2 %|2.2 %|
| [1881-02-01 p. 4](https://digi.bib.uni-mannheim.de/viewer/reichsanzeiger/film/042-7961/0100.jp2)|unusable|unusable|4.6 %|16.7 %|
| [1919-05-08 p. 2](https://digi.bib.uni-mannheim.de/viewer/reichsanzeiger/film/002-8962/0462.jp2)|28.4 %|44.7 %|95.2 %|71.4 %|
| [1919-05-08 p. 3](https://digi.bib.uni-mannheim.de/viewer/reichsanzeiger/film/002-8962/0462.jp2)|unusable|unusable|10.4 %|30.8 %|
| [1919-05-08 p. 4](https://digi.bib.uni-mannheim.de/viewer/reichsanzeiger/film/002-8962/0463.jp2)|unusable|unusable|10.2 %|31.5 %|
| [1921-09-22 p. 1](https://digi.bib.uni-mannheim.de/viewer/reichsanzeiger/film/020-8980/0264.jp2)|unusable|77.8 %|18.0 %|32.0 %|
| [1944-01-03 p. 1](https://digi.bib.uni-mannheim.de/viewer/reichsanzeiger/film/046-8487/0007.jp2)|29.4 %|34.8 %|14.0 %|21.0 %|12.0 %|

(1) Tesseract 4.0.0-alpha.20170703, script/Fraktur \
(2) Tesseract 4.0.0-beta.4, script/Fraktur \
(3) Tesseract 4.0.0, Fraktur_5000000 + voting

CER = Character error rate \
WER = Word error rate \
accuracy = 100 % - (error rate)

The accuracy was measures using the [ocr-evaluation-tools](https://github.com/ryanfb/ancientgreekocr-ocr-evaluation-tools). Please note that the ground truth was created manually and is known to contain errors, too. So in some cases Tesseract is right and the ground truth is wrong. That implies that the real error rates of Tesseract are a little bit lower. See [original data](https://digi.bib.uni-mannheim.de/~stweil/Reichsanzeiger/OCR-Genauigkeit/) for more details.
