# PaperCraft AI

**Free, professional PDF tools with AI superpowers. Merge, split, compress, convert, edit, protect and unlock PDFs, then summarize, translate, compare and chat with them, all in one open-source app.**

**Live app:** https://papercraft-ai-wit-abrar.streamlit.app/
**Code:** https://github.com/abrarhassanai573/PaperCraft-AI

## Why I built it

Most online PDF sites are limited, ask you to pay for basic features or hide the good tools behind a login. PaperCraft AI is my free, open-source alternative: the everyday PDF tools people use most, plus AI features that go further, like asking questions about a document, translating it into Urdu and Roman Urdu, or finding what changed between two versions.

## What it can do

The app has 29 tools in 7 categories. Pick a category pill at the top of the page or browse all of them.

### Organize PDF
| Tool | What it does |
| --- | --- |
| Merge PDF | Combine PDFs in the order you want. |
| Split PDF | Separate one page or a whole set into independent PDF files. |
| Remove Pages | Delete the pages you do not need. |
| Extract Pages | Pull the pages you need into a new PDF. |
| Reorder Pages | Rearrange pages into any order. |
| Visual Page Manager | See every page as a thumbnail and remove or reorder pages with clicks. |

### Optimize PDF
| Tool | What it does |
| --- | --- |
| Compress PDF | Reduce file size while keeping quality. |
| Repair PDF | Recover data from a damaged or corrupt PDF. |
| OCR PDF | Turn a scanned PDF into a searchable, selectable document. |

### Convert PDF
| Tool | What it does |
| --- | --- |
| PDF to JPG | Convert each page into a high-quality image. |
| JPG to PDF | Combine one or more images into a single PDF. |
| PDF to Word | Turn a PDF into an editable Word document. |
| Word to PDF | Convert DOC and DOCX files to PDF. |
| Excel to PDF | Convert spreadsheets to PDF. |
| PowerPoint to PDF | Turn slideshows into shareable PDFs. |
| PDF to Excel | Pull tables from a PDF into an Excel file. |

### Edit PDF
| Tool | What it does |
| --- | --- |
| Rotate PDF | Rotate one or every page to the angle you need. |
| Add Watermark | Stamp text over your pages to mark ownership. |
| Page Numbers | Add page numbers with a few clicks. |

### PDF Security
| Tool | What it does |
| --- | --- |
| Protect PDF | Encrypt a PDF with a password. |
| Unlock PDF | Remove password security. |
| Auto-Redact PDF | Detect emails, phone numbers, CNIC numbers and card numbers, and black them out. |

### Batch Tools
| Tool | What it does |
| --- | --- |
| Batch Processor | Run one operation (compress, watermark, rotate, page numbers) on many PDFs at once. |

### AI Intelligence
| Tool | What it does |
| --- | --- |
| AI Summarizer | Generate a concise summary of any document. |
| PDF to Markdown | Turn a PDF into clean Markdown for notes and docs. |
| Ask Your PDF | Chat with your document and get grounded answers. |
| Structured extraction | Pull structured data, such as invoice and form fields, out of a document. |
| Compare PDFs (AI) | Explain in plain language what changed between two versions. |
| Translate PDF | Translate a PDF's text, including Urdu and Roman Urdu. |

## How it works

- **Interface:** Streamlit, with a category-based layout and a card for every tool.
- **AI providers:** Gemini is the primary provider and Groq is the automatic fallback. If the first provider fails, the app tries the second, so AI tools keep working when one API is down or rate limited.
- **No hardcoded model names:** the AI client reads its model settings from secrets, so a model can be changed or replaced without editing the code.
- **Secrets:** API keys are stored in Streamlit Secrets and are never committed to GitHub.

## Run it locally

1. Clone the repository and install the requirements:

```bash
git clone https://github.com/abrarhassanai573/PaperCraft-AI.git
cd PaperCraft-AI
pip install -r requirements.txt
```

2. Add your API keys in `.streamlit/secrets.toml`:

```toml
GEMINI_API_KEY = "your-gemini-key"
GROQ_API_KEY = "your-groq-key"
```

3. Start the app:

```bash
streamlit run app.py
```

The PDF tools work without any API key. Keys are only needed for the AI Intelligence tools. On Streamlit Community Cloud, add the same keys under **App settings > Secrets**.

## Limitations

- OCR and AI tools work best on clear, well-scanned documents. Check the output before you rely on it.
- AI summaries, translations and comparisons can contain mistakes, so review them for anything important.
- Auto-Redact finds common patterns, so always check a redacted file before you share it.
- The free Streamlit and AI provider tiers have limits on file size, memory and usage.
