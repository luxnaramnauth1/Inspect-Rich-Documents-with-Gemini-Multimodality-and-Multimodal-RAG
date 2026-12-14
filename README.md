# GSP520: Inspect Rich Documents with Gemini Multimodality and Multimodal RAG

This project completes the Google Cloud Challenge Lab GSP520. It uses the Gen AI SDK
(`google-genai`) on Vertex AI to run multimodal prompts over text, images and video, then
builds a multimodal RAG pipeline over a PDF with citations.

## Contents

| File | Purpose |
|------|---------|
| `inspect_rich_documents_w_gemini_multimodality_and_multimodal_rag.ipynb` | Corrected lab notebook (Tasks 1.1–1.6 and 2.1–2.5) |
| `GSP520_Gemini_Multimodal_RAG_Project_Report.pdf` | Project report with code, outputs and descriptions for each cell |
| `build_report.py` | Script that generates the project report PDF (uses reportlab) |
| `README.md` | This file |

## Requirements

- A Google Cloud project with Vertex AI enabled and access to the Gemini model
- Python 3 with the packages:
  - `google-genai`
  - `pymupdf` (for PDF text and image extraction)
  - `reportlab` (only to rebuild the report)
- The lab helper module `utils/intro_multimodal_rag_utils.py` in the notebook's working directory

## Setup

1. Open the notebook in Vertex AI Workbench (Python 3 kernel).
2. Set the project and location in the first setup cell:

   ```python
   PROJECT_ID = "your-project-id"
   LOCATION = "global"
   ```

3. Confirm the model is available in your project. The notebook uses
   `gemini-3.5-flash-lite`. The lab reference run used `gemini-2.0-flash-001`; switch
   to that name if the model call fails.
4. Run the cells in order.

## Running the notebook

| Section | What it does |
|---------|--------------|
| Setup | Creates the client and a `generate()` helper |
| Task 1.1–1.2 | Multi-image understanding and comparison |
| Task 1.3–1.6 | Video description, tags, JSON answers and hashtag (video at `gs://spls/gsp520/google-pixel-8-pro.mp4`) |
| Task 2.1 | Extracts text and images from the PDF and builds embeddings |
| Task 2.2 | Defines the user query |
| Task 2.3 | Retrieves the top 10 chunks and prints citations with scores |
| Task 2.4 | Joins the chunk text into one context string |
| Task 2.5 | Sends the context and questions to Gemini and streams the answer |

## Common fixes

| Error | Fix |
|-------|-----|
| `'str' object has no attribute 'generate_content'` | Call `client.models.generate_content(model=..., contents=...)` through the `generate()` helper |
| `NameError: GenerationConfig` | Use `types.GenerateContentConfig` |
| `Part.from_uri() got an unexpected keyword argument 'uri'` | Use `file_uri=` |
| `SyntaxError` on `INSERT CORRECT ...` | Replace the placeholder with `Part.from_uri(...)` |
| `IndentationError` in the Task 2.4 loop | Indent the `append` line inside the loop |

## Rebuilding the report

```bash
pip install reportlab
python3 build_report.py
```

This writes `GSP520_Gemini_Multimodal_RAG_Project_Report.pdf` in the same folder.

## Notes

- Model outputs vary between runs. The outputs in the report come from the lab reference run.
- The helper module was not included with the shared material, so its behavior is inferred from how the notebook calls it.
