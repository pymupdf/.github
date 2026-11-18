<p align="center">
  <a href="https://github.com/pymupdf/PyMuPDF">
    <img src="https://pymupdf.pro/images/py-mupdf-github-icon.png" width="96px" alt="PyMuPDF logo"/>
  </a>
</p>

<h1 align="center">PyMuPDF</h1>

<p align="center">
  <strong>Layout-aware document engine for AI and a feature-rich Python toolkit for extracting, rendering and editing PDFs and other documents. Since version 2.0, its ML-based layout analysis turns PDFs and Office files into high-quality Markdown for RAG and agents, running fast on CPU and grounding every result to its source page.</strong><br/>
</p>

<p align="center">
  <a href="https://pypi.org/project/pymupdf"><img src="https://img.shields.io/pypi/v/pymupdf?label=PyMuPDF&color=blue" alt="PyMuPDF on PyPI"/></a>
  <a href="https://pypi.org/project/pymupdf4llm"><img src="https://img.shields.io/pypi/v/pymupdf4llm?label=pymupdf4llm&color=blue" alt="pymupdf4llm on PyPI"/></a>
  <a href="https://pymupdf.readthedocs.io?utm_source=github&utm_medium=referral&utm_campaign=pymupdf_github&utm_content=badges&utm_term=docs"><img src="https://img.shields.io/badge/docs-live-brightgreen" alt="Documentation"/></a>
  <a href="https://artifex.com/discord/artifex?utm_source=github&utm_medium=referral&utm_campaign=pymupdf_github&utm_content=badges&utm_term=discord"><img src="https://img.shields.io/discord/770681584617652264?color=6A7EC2&logo=discord&logoColor=white&label=Discord" alt="Discord"/></a>
  <a href="https://forum.mupdf.com?utm_source=github&utm_medium=referral&utm_campaign=pymupdf_github&utm_content=badges&utm_term=forum"><img src="https://img.shields.io/badge/Forum-ff6600?logo=python&logoColor=white" alt="Forum"/></a>
  <a href="https://huggingface.co/artifex-software"><img src="https://img.shields.io/badge/%F0%9F%A4%97_Hugging_Face-navy)" alt="Hugging Face"/></a>
  <a href="https://www.gnu.org/licenses/agpl-3.0.html"><img src="https://img.shields.io/badge/license-AGPL%20%7C%20Commercial-orange" alt="License"/></a>
</p>

---

## What we build

[PyMuPDF](#pymupdf--core-library) is a layout-aware document engine for AI and a feature-rich Python toolkit for extracting, rendering and editing PDFs and other documents. Since version 2.0, its ML-based layout analysis turns PDFs and Office files into high-quality Markdown for RAG and agents, running fast on CPU and [grounding](https://pymupdf.io/grounding/?utm_source=github&utm_medium=referral&utm_campaign=pymupdf_github&utm_content=documentation_link&utm_term=docs) every result to its source page.

---

## Repositories

### [PyMuPDF](https://github.com/pymupdf/PyMuPDF) — core library
[![Stars](https://img.shields.io/github/stars/pymupdf/PyMuPDF?style=social)](https://github.com/pymupdf/PyMuPDF/stargazers)
[![PyPI](https://img.shields.io/pypi/dm/pymupdf?label=PyPI%20downloads)](https://pypi.org/project/pymupdf)

The foundation of everything here. PyMuPDF wraps the MuPDF C engine and exposes a full Python API for reading, rendering, editing, and converting PDF, XPS, EPUB, MOBI, CBZ, Markdown and image files.

```bash
pip install pymupdf
```

```python
import pymupdf

doc = pymupdf.open("report.pdf")
page = doc[0]
print(page.get_text())           # extract text
print(doc.to_markdown())         # extract document as markdown
pix = page.get_pixmap(dpi=150)   # render to image
pix.save("page.png")
```

**Key capabilities:** Markdown input and output · text and image extraction · page rendering at any DPI · annotation create/edit/delete · redaction · PDF creation and merging · encryption · OCR via Rapid OCR and/or Tesseract · form fields · 10+ output formats

→ [Documentation](https://pymupdf.readthedocs.io?utm_source=github&utm_medium=referral&utm_campaign=pymupdf_github&utm_content=documentation_link&utm_term=docs) · [PyPI](https://pypi.org/project/pymupdf) · [Changelog](https://pymupdf.io/changelog)

---

### [pymupdf4llm](https://github.com/pymupdf/pymupdf4llm) — PDF → LLM-ready data
[![Stars](https://img.shields.io/github/stars/pymupdf/pymupdf4llm?style=social)](https://github.com/pymupdf/pymupdf4llm/stargazers)
[![PyPI](https://img.shields.io/pypi/dm/pymupdf4llm?label=PyPI%20downloads)](https://pypi.org/project/pymupdf4llm)

Turn any document into clean, structured data for RAG pipelines, vector stores, and LLM ingestion — in one line. No GPU, no cloud, no tokens required.

> Now part of PyMuPDF >= 2.0 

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

## Documentation & community

| Resource | Link |
|---|---|
| Full documentation | [pymupdf.readthedocs.io](https://pymupdf.readthedocs.io?utm_source=github&utm_medium=referral&utm_campaign=pymupdf_github&utm_content=documentation_community&utm_term=docs) |
| pymupdf4llm docs | [pymupdf.readthedocs.io/en/latest/pymupdf4llm](https://pymupdf.readthedocs.io/en/latest/pymupdf4llm?utm_source=github&utm_medium=referral&utm_campaign=pymupdf_github&utm_content=documentation_community&utm_term=docs) |
| Extraction demo | [huggingface.co/spaces/artifex-software/pymupdfextraction](https://huggingface.co/spaces/artifex-software/pymupdfextraction) |
| Discord | [pymupdf.io/discord/artifex](https://pymupdf.io/discord/artifex?utm_source=github&utm_medium=referral&utm_campaign=pymupdf_github&utm_content=documentation_community&utm_term=discord) |
| Forum | [forum.mupdf.com](https://forum.mupdf.com?utm_source=github&utm_medium=referral&utm_campaign=pymupdf_github&utm_content=documentation_community&utm_term=forum) |
| PyPI · PyMuPDF | [pypi.org/project/pymupdf](https://pypi.org/project/pymupdf) |
| PyPI · pymupdf4llm | [pypi.org/project/pymupdf4llm](https://pypi.org/project/pymupdf4llm)|
| Bug reports & issues | [github.com/pymupdf/PyMuPDF/issues](https://github.com/pymupdf/PyMuPDF/issues) |

---

## License

All repositories in this organisation are available under the **[GNU AGPL v3](https://www.gnu.org/licenses/agpl-3.0.html)** for open-source use, and under a **commercial licence** for proprietary applications. Commercial licences are available from [Artifex Software](https://artifex.com/licensing?utm_source=github&utm_medium=referral&utm_campaign=pymupdf_github&utm_content=footer&utm_term=license) — the creators and maintainers of MuPDF, PyMuPDF, and this organisation.

---

<p align="center">
  <sub>Maintained by <a href="https://artifex.com?utm_source=github&utm_medium=referral&utm_campaign=pymupdf_github&utm_content=footer&utm_term=website">Artifex Software, Inc.</a> · <a href="https://pymupdf.io?utm_source=github&utm_medium=referral&utm_campaign=pymupdf_github&utm_content=footer&utm_term=website">pymupdf.io</a></sub>
</p>
