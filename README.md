# Fictional Library & Examination FAQ — local RAG demo

## What this is
A reproducible command-line retrieval-augmented Q&A prototype. It loads the fictional TXT/PDF sample corpus, splits text into word chunks, builds TF-IDF vectors, ranks chunks with cosine similarity, and displays the source ID, page and exact retrieved text. It abstains when no chunk meets the threshold.

**Execution mode:** local Python command-line application; no server, API key, cloud service or credentials.
**Python:** 3.10+ recommended.

## Setup in VS Code
1. Install Python 3.10+ and the VS Code Python extension.
2. Open this project folder in VS Code (`File → Open Folder`).
3. Open Terminal → New Terminal.
4. Create and activate a virtual environment:

   Windows PowerShell:
   ```powershell
   py -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```

   macOS/Linux:
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

5. Install dependencies:
   ```bash
   python -m pip install -r requirements.txt
   ```

## Exact run commands
From the project root:

```bash
python src/rag_faq.py
```

Run the labelled test set:
```bash
python src/rag_faq.py --test
```

Try a smaller chunk size / greater overlap:
```bash
python src/rag_faq.py --chunk-size 40 --overlap 10
```

Adjust the abstention threshold:
```bash
python src/rag_faq.py --threshold 0.12
```

Exit with `exit`, `quit`, Ctrl+C or Ctrl+D.

## Add your own documents safely
Copy additional `.txt` or permitted text-based `.pdf` files into `data/`. Do not overwrite the supplied samples. For TXT files include a line such as `Source ID: YOUR-ID`. For PDFs, add the source ID to `manifest.csv`; the demo currently assigns `LIB-PDF-006` to the included two-page sample and `UNKNOWN` to other PDFs unless you extend the metadata loader. Run the application again to re-ingest.

## Included evidence and exercises
- `manifest.csv`: filename, source ID, publication date, allowed audience, extraction status.
- `queries_labeled.csv`: eight questions labelled before running; two are intentionally unsupported.
- `data/approved_two_page_sample.pdf`: original fictional two-page PDF used for extraction exercise.
- `data/approved_two_page_sample.pdf.txt`: same fictional page text in readable form for visual/text comparison.
- `data/chunk_boundary_demo.txt`: boundary experiment source.
- `evaluation.csv`: populated from the actual test execution in this build environment; rerun `--test` after changes and update it with your local output.

## RAG architecture and data stored between paths

```text
INGESTION
TXT/PDF files
   → extract text + page
   → attach source_id / filename / page
   → word chunking
   → TF-IDF vectorization
   → in-memory chunk records + vector matrix

QUERY
question
   → vectorize with same fitted vocabulary
   → cosine similarity search
   → threshold + top-k
   → labeled evidence excerpts OR NO_EVIDENCE
```

The shared store is the in-memory chunk collection (text + source metadata) and fitted TF-IDF vocabulary/vector matrix. Nothing is persisted to a database between runs; the files remain the source of truth.

## Required exercise notes
1. **RAG comparison:** General answer: “Leave policies vary by employer; check your organization’s handbook.” Grounded answer: “The fictional handbook grants full-time employees 18 paid annual leave days per calendar year; requests should be submitted at least five working days ahead and require supervisor approval.” The grounded version is traceable to `LIB-HR-001`.
2. **PDF extraction:** `pypdf` extracts each PDF page separately. Compare the extracted page text in the CLI output with `data/approved_two_page_sample.pdf.txt` and visually open the PDF in VS Code or a PDF viewer. Record any missing/malformed text in `pdf_inspection.md`. The PDF is generated from fictional text for this exercise.
3. **100-word chunking:** `python src/chunk_exercise.py` prints the exact 40-word windows with 10-word overlap and start offsets for a controlled 100-word passage.
4. **Three vector records:** the main application creates chunk records carrying source ID and page, then vectorizes them. Use `--test` to inspect retrieval matches and scores.
5. **Context construction:** evidence is printed with `[source_id | page]`; if no result passes the threshold, status is `NO_EVIDENCE`.
6. **Boundary experiment:** run:
   ```bash
   python src/rag_faq.py --chunk-size 40 --overlap 0
   python src/rag_faq.py --chunk-size 40 --overlap 10
   ```
   Ask: `What time does the quiet study room close on weekdays?` Compare whether the exact sentence appears in retrieved text. Chunk boundaries are word-based and source text is preserved in each chunk. In the executed test, the target sentence was present in the retrieved text with both overlap settings; overlap=10 raised the top similarity score from about 0.328 to 0.377. This is a small improvement in ranking confidence, not a change from failure to success. See `evaluation.csv` for the recorded run.

## Known limitations
- TF-IDF is a lexical vector representation, not a neural semantic embedding; paraphrases may retrieve poorly.
- Answers are extractive evidence display, not generated prose. No LLM is called.
- The threshold is corpus-dependent and should be calibrated using held-out questions.
- PDF extraction quality depends on selectable text; scanned/image-only PDFs need OCR, which is not included.
- PDF metadata is minimal; add manifest-driven metadata handling before using arbitrary PDFs.

## Privacy and reproducibility
Use only fictional, public, or otherwise approved documents. Do not commit `.env`, credentials, private documents, `.venv`, model caches or personal data. `.gitignore` excludes common local artifacts.
