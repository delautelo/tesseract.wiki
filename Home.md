Welcome to the tesseract wiki!
* Try the simple tesseract sample Reference: 
https://stackoverflow.com/questions/50951955/pytesseract-tesseractnotfound-error-tesseract-is-not-installed-or-its-not-i
1. Install Tesseract OCR ==> https://github.com/UB-Mannheim/tesseract/wiki
2. Add Tesseract path to your System Environment. i.e. Edit system variables.
3. Run pip install pytesseract and pip install tesseract
4. Add this line to your python script every time
pytesseract.pytesseract.tesseract_cmd = 'C:/OCR/Tesseract-OCR/tesseract.exe'  # your path may be different
5. Run the code.
