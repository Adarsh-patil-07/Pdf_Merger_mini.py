# PDF Merger using Python

This is a simple Python project that merges multiple PDF files into a single PDF.  
The program takes PDF file names as input and combines them using the **PyPDF2** library.

---

## 📌 Features
- Merge unlimited PDFs
- Easy to use
- Output file automatically saved as `merged-pdf.pdf`

---

## 🛠 How to Run

from PyPDF2 import PdfWriter

merger = PdfWriter()

pdfs = []

n  = int(input(" How many Pdf do you want to Merge ?\n"))

for i in range(0,n):
    name = input(f"Enter the name of PDF {i + 1}:")
    pdfs.append(name)

for pdf in pdfs:
    merger.append(pdf)

merger.write("merged-pdf.pdf")
merger.close()


## 📂 PDF-Merger
│── merge.py
│── a.pdf
│── b.pdf
│── c.pdf
│── README.md






