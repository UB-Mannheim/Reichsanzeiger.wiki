Welcome to the Reichsanzeiger wiki!

[![Gefördert durch die Deutsche Forschungsgemeinschaft](https://www2.bib.uni-mannheim.de/dfg_logo_schriftzug_blau_foerderung_klein.jpg)](https://www.dfg.de/)<br>
This work was partially funded by the Deutsche Forschungsgemeinschaft (DFG, German Research Foundation) – [422758594](https://gepris.dfg.de/gepris/projekt/422758594?language=en) (2019–2024)<br>
Diese Arbeit wurde teilweise gefördert durch die Deutsche Forschungsgemeinschaft (DFG) – [422758594](https://gepris.dfg.de/gepris/projekt/422758594?language=de) (2019–2024)

## Digital edition of the Reichsanzeiger

The [digital edition of the Reichsanzeiger](https://digi.bib.uni-mannheim.de/periodika/reichsanzeiger/) is prepared by Mannheim University Library. Report any issues [here](https://github.com/UB-Mannheim/Reichsanzeiger/issues).

## News

Here we inform about changes in the digital presentation.

### 2019–2024
A [new online edition](https://digi.bib.uni-mannheim.de/periodika/zeitungen) for the years 1871–1945 (Deutsches Reich, Weimarer Republik, NS-Zeit) could be prepared thanks to funding from [Deutsche Forschungsgemeinschaft (DFG)](https://www.dfg.de/). It is also available in the German Digital Library [Deutsches Zeitungsportal](https://www.deutsche-digitale-bibliothek.de/newspaper).

### 2020-11-21
The years [1828](https://digi.bib.uni-mannheim.de/periodika/reichsanzeiger/ausgaben/1828) and [1829](https://digi.bib.uni-mannheim.de/periodika/reichsanzeiger/ausgaben/1829) are now completed by paperscans.

### 2020-11-18
For most issues the date is now shown.

### 2018-06-11
FESS had a configuration value which told it to delete an index older than 300 days. So it did now. That means it is currently building a new index. Until that process is finished, search results from the FESS search will be incomplete.

### 2017-08-02
OCR for Reichsanzeiger was just finished when Ray Smith published [new trained OCR models](https://github.com/tesseract-ocr/tessdata/commit/3a94ddd47be01fd897cbe31f05cbd2301454cf8a) for Tesseract. These new models are very promising, because they improve OCR for Fraktur a lot, although there are also some regressions (missing paragraph character, bugs like ß/B confusion in word list). So as soon as that bugs are fixed, there will be a new round trip of OCR. Compare some [new results](https://digi.bib.uni-mannheim.de/periodika/reichsanzeiger/ocr/film/tesseract-4.0.0-alpha.20170801/001-1879/0011.hocr) with the [old ones](https://digi.bib.uni-mannheim.de/periodika/reichsanzeiger/ocr/film/tesseract-4.0.0-alpha.20170703/001-1879/0011.hocr).

### 2017-08-01
OCR for all images is finished! We now have more than 360,000 text files produced by Tesseract.

### 2017-07-29
Since a couple of days there is also a new experimental search index which allows [fuzzy searchs](http://ub-backup.bib.uni-mannheim.de:8080/search/?q=Berlin~) tolerating some of the errors made by OCR. It is using the [Fess](https://github.com/codelibs/fess) Enterprise Search Server. (2017-08-02: updated URL)

We now have nearly 340.000 scans processed by OCR, and most of them are already in our search index.

### 2017-07-20
Now more than 250,000 scans can be [searched locally](https://digi.bib.uni-mannheim.de/periodika/reichsanzeiger/suche/). The search is based on [Xapian Omega](https://xapian.org/docs/omega/overview.html).

### 2017-07-09
A week ago we started OCR again with an improved Fraktur model for Tesseract (still based on Tesseract 3.05 technology, so not using LSTM). We use four compute servers with 72 (32+16+16+8) Tesseract processes simultaneously. That increased the number of scans covered by OCR from 54,000 to more than 120,000 up to now, and hopefully we'll have processed all scans in a few weeks.

![oaclmmopbnobibdn](https://user-images.githubusercontent.com/5199995/28209373-9109289a-6892-11e7-877c-c3f50a4f6e88.png)

### 2017-07-08
The search service offered by digi.bib.uni-mannheim.de had to be stopped because both increased usage and more than doubled OCR data required too much server resources for the approximate search.

## Notes

Problems (bad scans, missing journal issues) and other notes related to the digital presentation
are documented [here](Notes).
