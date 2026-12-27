# PDF extraction inspection record

Source: `data/approved_two_page_sample.pdf` (fictional, created for this project)

Visual check: open the PDF in VS Code with a PDF viewer extension or in your system PDF viewer. Compare page 1 and page 2 with `data/approved_two_page_sample.pdf.txt`.

Extraction check: run `python src/rag_faq.py --test`; the loader uses `pypdf` and emits one record per PDF page.

Record your local observation after running:
- Page 1 extraction: selectable text was extracted by pypdf; no missing text was detected in the automated text extraction check. Visual comparison still needs to be completed in a PDF viewer.
- Page 2 extraction: selectable text was extracted by pypdf; no missing text was detected in the automated text extraction check. Visual comparison still needs to be completed in a PDF viewer.
- Differences from text reference: [fill after inspection]

The test PDF contains selectable text, not scanned images. OCR is outside this starter's scope.
