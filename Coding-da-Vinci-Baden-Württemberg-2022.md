## Coding da Vinci Baden-Württemberg 2022

### Datenset „Historische Zeitung“

Die UB Mannheim stellt online Scans und per OCR erzeugte Volltexte für mehr als 700000 Seiten der Zeitung „Deutscher Reichsanzeiger und Preußischer Staatsanzeiger“ aus dem Erscheinungszeitraum 1819 bis 1945 unter der freien Lizenz Public Domain Mark 1.0 bereit.
Als Staatszeitung war diese Zeitung amtliches Verkündungsblatt für beispielsweise Warenzeichen (mit zahlreichen Abbildungen). Sie enthält aber auch unzählige Nachrichten und Agenturberichte aus Deutschland und der gesamten Welt.

Denkbare Anwendungsbeispiele:
* textuelle Auswertungen wie beim Google Books Ngram Viewer (https://books.google.com/ngrams)
* Identifizierung von geographischen Namen, Ort- und Personennamen (named entity recognition)
   * Landkarten mit den referenzierten Ortsnamen
   * Personen
* Klassifizierung der Warenzeichenbilder per KI
* Visualisierung historischer Ereignisse unter Verwendung von zeitgenössischen Zeitungsmeldungen
* ...


Der Datensatz umfasst fast 2 Millionen Dateien / rund 1,2 TB Daten von insgesamt 8 OCR-Läufen (davon drei komplett). Beschränkt man sich auf einen OCR-Lauf, sind es rund 370000 Dateien / 229 GB Daten. Je nach gewünschter Anwendung wird nur eine Teilmenge davon benötigt, beispielsweise nur bestimmte Jahrgänge oder nur Ausgaben mit Warenzeichen.

Alle gescannten Seiten bzw. Doppelseiten sind im Format [JPEG 2000](https://de.wikipedia.org/wiki/JPEG_2000) verfügbar. Zusätzlich können sie über einen Image Server im [JPEG-Format](https://de.wikipedia.org/wiki/JPEG) – wahlweise auch als Ausschnitt – abgerufen werden.

Die OCR-Ergebnisse liegen im freien Format [hOCR](https://de.wikipedia.org/wiki/HOCR_(Standard)) (in HTML beschriebene OCR-Ergebnisse) vor und lassen sich direkt mit den zugehörigen Digitalisaten (Seitenscans) verknüpfen, die ebenfalls frei abrufbar sind.

### Tipps zum Datenverarbeitung

#### Download Bilder (Digitalisate, Seitenscans)

Die vollständigen Bilder in maximaler Qualität liegen im Format JPEG-2000 vor (siehe Link unten). Je nach Anwendung ist es aber gar nicht notwendig, diese sehr großen Dateien herunterzuladen: alle Bilder lassen sich auch über einen Image-Server ganz oder auszugsweise in wählbarer Auflösung abrufen. Beispiele:

* komplettes Bild als JPEG-Datei in voller Größe – https://digi.bib.uni-mannheim.de/reichsanzeiger.fcgi?FIF=/reichsanzeiger/film/127-9533/0198.jp2&CVT=jpeg
* komplettes Bild im JPEG-Format mit Angabe der gewünschten Breite – https://digi.bib.uni-mannheim.de/reichsanzeiger.fcgi?FIF=/reichsanzeiger/film/127-9533/0198.jp2&WID=240&CVT=jpeg<br>![Bildbeispiel](https://digi.bib.uni-mannheim.de/reichsanzeiger.fcgi?FIF=/reichsanzeiger/film/127-9533/0198.jp2&WID=240&CVT=jpeg)
* Bildausschnitt im JPEG-Format – https://digi.bib.uni-mannheim.de/reichsanzeiger.fcgi?FIF=/reichsanzeiger/film/127-9533/0198.jp2&RGN=0.75,0.8,0.1,0.09&WID=240&CVT=jpeg<br>![Bildbeispiel](https://digi.bib.uni-mannheim.de/reichsanzeiger.fcgi?FIF=/reichsanzeiger/film/127-9533/0198.jp2&RGN=0.75,0.8,0.1,0.09&WID=240&CVT=jpeg)

Weitere Möglichkeiten des dabei verwendeten Protokolls ([Internet Imaging Protocol](https://en.wikipedia.org/wiki/Internet_Imaging_Protocol)) findet man in der entsprechenden [Dokumentation](https://iipimage.sourceforge.io/documentation/protocol/).

Ebenfalls möglich ist ein Abruf mit dem verbreiteten Protokoll IIIF ([https://de.wikipedia.org/wiki/International_Image_Interoperability_Framework](International Image Interoperability Framework)), siehe [Dokumentation](https://iipimage.sourceforge.io/documentation/iiif/).

* Bildausschnitt im JPEG-Format – https://digi.bib.uni-mannheim.de/reichsanzeiger.fcgi?IIIF=/reichsanzeiger/film/127-9533/0198.jp2/5200,2650,860,1400/240,/0/default.jpg<br>![Bildausschnitt](https://digi.bib.uni-mannheim.de/reichsanzeiger.fcgi?IIIF=/reichsanzeiger/film/127-9533/0198.jp2/5200,2650,860,1400/240,/0/default.jpg)

#### Download OCR-Daten

Die OCR-Daten im Format hOCR lassen sich beispielsweise mit dem Kommandozeilenprogramm [`wget`](https://de.wikipedia.org/wiki/Wget) herunterladen. Für die neuesten OCR-Ergebnisse (siehe Link unten) ist das entsprechende Kommando

    wget -m -np https://digi.bib.uni-mannheim.de/periodika/reichsanzeiger/ocr/film/tesseract-5.0.0-20211201/

Dafür braucht man viel Speicherplatz, hier beispielsweise rund 230 GB!

### Links

* Coding da Vinci Baden-Württemberg 2022 – https://codingdavinci.de/de/events/baden-wuerttemberg-2022
   * Datenportal – https://codingdavinci.de/daten/deutscher-reichsanzeiger-und-preussischer-staatsanzeiger
* Beschreibung und Einstieg – https://digi.bib.uni-mannheim.de/periodika/reichsanzeiger/
* Volltextsuche für die gesamte Zeitung – https://digi.bib.uni-mannheim.de/fess/
* Datensatz – https://digi.bib.uni-mannheim.de/periodika/reichsanzeiger/ocr/film/
   * Scans der (Doppel-)Seiten
      * Originale im JPEG-2000-Format (12 TB) –  https://ub-backup.bib.uni-mannheim.de/reichsanzeiger/
   * OCR-Ergebnisse im hOCR-Format
      * erzeugt 2017 mit Tesseract 3 (vollständig, 288 GB) – https://digi.bib.uni-mannheim.de/periodika/reichsanzeiger/ocr/film/tesseract-3.x/
      * erzeugt 2017 mit Tesseract 4 (vollständig, 237 GB) – https://digi.bib.uni-mannheim.de/periodika/reichsanzeiger/ocr/film/tesseract-4.0.0-alpha.20170703/
      * erzeugt 2018 mit Tesseract 4 (vollständig, 229 GB) – https://digi.bib.uni-mannheim.de/periodika/reichsanzeiger/ocr/film/tesseract-4.0.0-20181201/
      * erzeugt 2021 mit Tesseract 5 (vollständig, 229 GB) – https://digi.bib.uni-mannheim.de/periodika/reichsanzeiger/ocr/film/tesseract-5.0.0-20211201/
   * OCR-Ergebnisse im ABBYY-Format (Auswahl, 65 GB) – https://digi.bib.uni-mannheim.de/periodika/reichsanzeiger/ocr/film/abbyy/abbyy/
   * OCR-Ergebnisse im ALTO-Format (Auswahl, 102 GB) – https://digi.bib.uni-mannheim.de/periodika/reichsanzeiger/ocr/film/abbyy/alto/
* UB Mannheim – https://www.bib.uni-mannheim.de/
