<p align="center">
  <a href="https://pymupdf.io?utm_source=github&utm_medium=referral&utm_campaign=pymupdf_github&utm_content=logo&utm_term=website">
    <img src="https://pymupdf.pro/images/py-mupdf4llm-github-icon.png" width="96px" alt="PyMuPDF logo"/>
  </a>
</p>

<h1 align="center">PyMuPDF</h1>

<p align="center">
  <strong>High-performance Python libraries for PDF processing, data extraction, and LLM document pipelines.</strong><br/>
</p>

<p align="center">
  <a href="https://pypi.org/project/pymupdf"><img src="https://img.shields.io/pypi/v/pymupdf?label=PyMuPDF&color=blue" alt="PyMuPDF on PyPI"/></a>
  <a href="https://pypi.org/project/pymupdf4llm"><img src="https://img.shields.io/pypi/v/pymupdf4llm?label=pymupdf4llm&color=blue" alt="pymupdf4llm on PyPI"/></a>
  <a href="https://pymupdf.readthedocs.io?utm_source=github&utm_medium=referral&utm_campaign=pymupdf_github&utm_content=badges&utm_term=docs"><img src="https://img.shields.io/badge/docs-live-brightgreen" alt="Documentation"/></a>
  <a href="https://artifex.com/discord/artifex?utm_source=github&utm_medium=referral&utm_campaign=pymupdf_github&utm_content=badges&utm_term=discord"><img src="https://img.shields.io/discord/770681584617652264?color=6A7EC2&logo=discord&logoColor=white&label=Discord" alt="Discord"/></a>
  <a href="https://forum.mupdf.com?utm_source=github&utm_medium=referral&utm_campaign=pymupdf_github&utm_content=badges&utm_term=forum"><img src="https://img.shields.io/badge/Forum-ff6600?logo=python&logoColor=white" alt="Forum"/></a>
  <a href="https://www.gnu.org/licenses/agpl-3.0.html"><img src="https://img.shields.io/badge/license-AGPL%20%7C%20Commercial-orange" alt="License"/></a>
</p>

---

## What we build

This organisation maintains Python libraries for working with PDF and other document formats — from low-level manipulation to LLM-ready data extraction.

---

## Repositories

### [PyMuPDF](https://github.com/pymupdf/PyMuPDF) — core library
[![Stars](https://img.shields.io/github/stars/pymupdf/PyMuPDF?style=social)](https://github.com/pymupdf/PyMuPDF/stargazers)
[![PyPI](https://img.shields.io/pypi/dm/pymupdf?label=PyPI%20downloads)](https://pypi.org/project/pymupdf)

The foundation of everything here. PyMuPDF wraps the MuPDF C engine and exposes a full Python API for reading, rendering, editing, and converting PDF, XPS, EPUB, MOBI, CBZ, and image files.

```bash
pip install pymupdf
```

```python
import pymupdf

doc = pymupdf.open("report.pdf")
page = doc[0]
print(page.get_text())           # extract text
pix = page.get_pixmap(dpi=150)   # render to image
pix.save("page.png")
```

**Key capabilities:** text and image extraction · page rendering at any DPI · annotation create/edit/delete · redaction · PDF creation and merging · encryption · OCR via Tesseract · form fields · 10+ output formats

→ [Documentation](https://pymupdf.readthedocs.io?utm_source=github&utm_medium=referral&utm_campaign=pymupdf_github&utm_content=documentation_link&utm_term=docs) · [PyPI](https://pypi.org/project/pymupdf) · [Changelog](https://pymupdf.readthedocs.io/en/latest/changes.html)

---

### [pymupdf4llm](https://github.com/pymupdf/pymupdf4llm) — PDF → LLM-ready data
[![Stars](https://img.shields.io/github/stars/pymupdf/pymupdf4llm?style=social)](https://github.com/pymupdf/pymupdf4llm/stargazers)
[![PyPI](https://img.shields.io/pypi/dm/pymupdf4llm?label=PyPI%20downloads)](https://pypi.org/project/pymupdf4llm)

Turn any document into clean, structured data for RAG pipelines, vector stores, and LLM ingestion — in one line. No GPU, no cloud, no tokens required.

```bash
pip install pymupdf4llm
```

```python
import pymupdf4llm

md   = pymupdf4llm.to_markdown("paper.pdf")       # Markdown
data = pymupdf4llm.to_json("paper.pdf")           # JSON with bboxes
text = pymupdf4llm.to_text("paper.pdf")           # plain text
```

**Key capabilities:** layout-aware extraction · multi-column reading order · table detection → Markdown · smart hybrid OCR (only where needed) · page chunking with metadata · LlamaIndex and LangChain integrations · 10–250× cheaper than vision-LLM approaches

→ [Documentation](https://pymupdf.readthedocs.io/en/latest/pymupdf4llm/) · [PyPI](https://pypi.org/project/pymupdf4llm) · [Live demo](https://demo.pymupdf.io)

---

### [langchain-pymupdf4llm](https://github.com/pymupdf/langchain-pymupdf4llm) — LangChain integration
[![PyPI](https://img.shields.io/pypi/v/langchain-pymupdf4llm?color=blue)](https://pypi.org/project/langchain-pymupdf4llm)

A drop-in LangChain document loader and parser backed by pymupdf4llm. Extracts PDF content as Markdown and feeds it directly into any LangChain retrieval chain.

```bash
pip install langchain-pymupdf4llm
```

```python
from langchain_pymupdf4llm import PyMuPDF4LLMLoader

loader = PyMuPDF4LLMLoader("document.pdf", mode="single")
docs = loader.load()
```

→ [PyPI](https://pypi.org/project/langchain-pymupdf4llm)

---

### [pymupdf4llm-mcp](https://github.com/pymupdf/pymupdf4llm-mcp) — MCP server
[![PyPI](https://img.shields.io/pypi/v/pymupdf4llm-mcp?color=blue)](https://pypi.org/project/pymupdf4llm-mcp)

An MCP (Model Context Protocol) server exposing pymupdf4llm as a tool. Gives any MCP-compatible AI client (Claude, Cursor, Windsurf) direct access to PDF-to-Markdown extraction.

```bash
uvx pymupdf4llm-mcp@latest stdio
```

→ [PyPI](https://pypi.org/project/pymupdf4llm-mcp)

---

### [PyMuPDF-Utilities](https://github.com/pymupdf/PyMuPDF-Utilities) — demos & examples
[![Stars](https://img.shields.io/github/stars/pymupdf/PyMuPDF-Utilities?style=social)](https://github.com/pymupdf/PyMuPDF-Utilities/stargazers)

A collection of working example scripts, Jupyter notebooks, and GUI demos built on PyMuPDF. Covers image handling, annotation workflows, data extraction patterns, and more — useful as a recipe book alongside the official documentation.

→ [Browse examples](https://github.com/pymupdf/PyMuPDF-Utilities/tree/master/examples)

---

### [pymupdf-fonts](https://github.com/pymupdf/pymupdf-fonts) — optional font collection

An optional font package extending the fonts available for text output in PyMuPDF. Includes additional Unicode-compatible typefaces beyond the 14 standard PDF fonts.

```bash
pip install pymupdf-fonts
```

---

## Supported document formats

| Format | PyMuPDF | pymupdf4llm |
|---|:---:|:---:|
| PDF (all versions, encrypted) | ✅ | ✅ |
| XPS / OpenXPS | ✅ | ✅ |
| EPUB / MOBI / FB2 | ✅ | ✅ |
| CBZ / CBT (comic book) | ✅ | — |
| Images (PNG, JPG, TIFF…) | ✅ | ✅ (with OCR) |
| DOCX / XLSX / PPTX / HWP | — | ✅ (Pro only) |
| SVG | ✅ (limited) | — |

---

## Documentation & community

| Resource | Link |
|---|---|
| Full documentation | https://pymupdf.readthedocs.io?utm_source=github&utm_medium=referral&utm_campaign=pymupdf_github&utm_content=documentation_community&utm_term=docs |
| pymupdf4llm docs | https://pymupdf.readthedocs.io/en/latest/pymupdf4llm?utm_source=github&utm_medium=referral&utm_campaign=pymupdf_github&utm_content=documentation_community&utm_term=docs |
| Live demo | https://demo.pymupdf.io?utm_source=github&utm_medium=referral&utm_campaign=pymupdf_github&utm_content=documentation_community&utm_term=demo |
| Discord | https://pymupdf.io/discord/artifex?utm_source=github&utm_medium=referral&utm_campaign=pymupdf_github&utm_content=documentation_community&utm_term=discord |
| Forum | https://forum.mupdf.com?utm_source=github&utm_medium=referral&utm_campaign=pymupdf_github&utm_content=documentation_community&utm_term=forum |
| PyPI · PyMuPDF | https://pypi.org/project/pymupdf |
| PyPI · pymupdf4llm | https://pypi.org/project/pymupdf4llm |
| Bug reports & issues | https://github.com/pymupdf/PyMuPDF/issues |

---

## License

All repositories in this organisation are available under the **[GNU AGPL v3](https://www.gnu.org/licenses/agpl-3.0.html)** for open-source use, and under a **commercial licence** for proprietary applications. Commercial licences are available from [Artifex Software](https://artifex.com/licensing?utm_source=github&utm_medium=referral&utm_campaign=pymupdf_github&utm_content=footer&utm_term=license) — the creators and maintainers of MuPDF, PyMuPDF, and this organisation.

---

<p align="center">
  <sub>Maintained by <a href="https://artifex.com?utm_source=github&utm_medium=referral&utm_campaign=pymupdf_github&utm_content=footer&utm_term=website">Artifex Software, Inc.</a> · <a href="https://pymupdf.io?utm_source=github&utm_medium=referral&utm_campaign=pymupdf_github&utm_content=footer&utm_term=website">pymupdf.io</a></sub>
</p>
