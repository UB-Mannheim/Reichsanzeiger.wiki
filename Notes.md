# Notes for the digital edition of Staatsanzeiger / Reichsanzeiger

## Duplicate scans

- [142-9550/0358](https://digi.bib.uni-mannheim.de/viewer/reichsanzeiger/film/142-9550/0358.jp2) and [142-9550/0359](https://digi.bib.uni-mannheim.de/viewer/reichsanzeiger/film/142-9550/0359.jp2)
- [020-7939/0064](https://digi.bib.uni-mannheim.de/viewer/reichsanzeiger/film/020-7939/0064.jp2) and [020-7939/0065](https://digi.bib.uni-mannheim.de/viewer/reichsanzeiger/film/020-7939/0065.jp2)

## Known OCR and scan problems

- High constrast [142-9550/0471](https://digi.bib.uni-mannheim.de/viewer/reichsanzeiger/film/142-9550/0471.jp2) ([ocr](https://digi.bib.uni-mannheim.de/periodika/reichsanzeiger/ocr/film/tesseract-4.0.0-alpha.20170703/142-9550/0471.hocr), [best ocr](https://ub-backup.bib.uni-mannheim.de/~stweil/tesseract-4.0.0-alpha.20170915-13-g88336/142-9550/0471.hocr)), left side very light, right side light / dark.

- Translucent [005-7924/0223](https://digi.bib.uni-mannheim.de/viewer/reichsanzeiger/film/005-7924/0223.jp2) ([ocr](https://digi.bib.uni-mannheim.de/periodika/reichsanzeiger/ocr/film/tesseract-4.0.0-alpha.20170703/005-7924/0223.hocr), [best ocr](https://ub-backup.bib.uni-mannheim.de/~stweil/tesseract-4.0.0-alpha.20170915-13-g88336/005-7924/0223.hocr)). Such scans need very much time with Tesseract, and Tesseract reports many diacritics. Those scans result in very bad OCR results, typically with long sequences of 11111.

- Skewed scans with different angles for left and right side [056-9937/0014](https://digi.bib.uni-mannheim.de/viewer/reichsanzeiger/film/056-9937/0014.jp2), 072-7991/0011 ([ocr](https://digi.bib.uni-mannheim.de/periodika/reichsanzeiger/ocr/film/tesseract-4.0.0-alpha.20170703/072-7991/0011.hocr)). Those scans result in very bad OCR results, typically with long sequences of 11111.

## OCR problems with Tesseract

### OCR of tables

- Extremely high resource needs for Tesseract OCR [030-8471/0651](https://digi.bib.uni-mannheim.de/viewer/reichsanzeiger/film/030-8471/0651.jp2), double page with large tables takes about 2600 s.

- Wrong table decomposition (OCR does not respect table columns) [167-9449/0015](https://digi.bib.uni-mannheim.de/viewer/reichsanzeiger/film/167-9449/0015.jp2) ([ocr](https://digi.bib.uni-mannheim.de/periodika/reichsanzeiger/ocr/film/tesseract-4.0.0-alpha.20170703/167-9449/0015.hocr)), see wrong text _Gebiet des Generalgouvernements Türkei_.

## Incomplete issues

- 1888 / 66 (starts with Beilage)


## Elements for meta data

- Erste Beilage
- Zweite Beilage
- ...
- Sechste Beilage
- Warenzeichenbeilage
- Deutsche Verlustlisten
- Zentral-Handelsregister für das Deutsche Reich


## List of special pages / microfilms

- film/041-9922/0495.jp2 right: Feracop Mikrofilm-Lohndienst (10.9.93)
- film/041-9922/0496.jp2 left: Feracop Mikrofilm-Lohndienst (10.9.93)
