# Text recognition (OCR)

## Technology

OCR is currently (2017) done using Tesseract 4.0.0-alpha.20170703.
That version supports text recognition by a neural network (LSTM),
but does not use it for Fraktur, so our text recognition is based
on a Tesseract 3 training model.

## Known problems

Tesseract also uses a dictionary. This leads to funny unwanted
results, because it "detects" words like
[_computer_](https://ub-backup.bib.uni-mannheim.de/cgi-bin/omega?P=computer) or
[_Internet_](https://ub-backup.bib.uni-mannheim.de/cgi-bin/omega?P=internet)
which did definitely not exist before 1945.
