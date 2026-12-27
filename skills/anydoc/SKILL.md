---
name: anydoc
description: "Use when converting office documents (doc, docx, odt, rtf, epub, pdf, ppt, pptx, xls, xlsx, ods, odp, csv) to GitHub-Flavored Markdown via the anydoc CLI (firecrawl/anydoc, Rust). For RAG ingest, LLM-readable docs, or piping document text into prompts."
version: 0.1.0
author: Kiberslav
license: MIT
metadata:
  hermes:
    tags: [documents, markdown, converters, rag]
---

# anydoc — документы в Markdown

Firecrawl's `anydoc` конвертирует офисные документы в GitHub-Flavored Markdown. Один вызов — один файл. Чистый stdout, ничего лишнего, сканированные PDF не распознаёт (нужен OCR/Docling).

## Установка

```bash
npm install -g @firecrawl/anydoc   # готовый бинарь, рекомендуется
# или из исходников: cargo install anydoc — не подходит, на crates.io только библиотека
# или pip install firecrawl-anydoc
```

## Использование

```bash
anydoc report.docx              # Markdown в stdout
anydoc slides.pptx -o slides.md # в файл
anydoc - --format csv < data.csv # stdin (формат указать обязательно)
anydoc --help
```

Поддерживаемые входы: doc, docx, odt, rtf, epub, pdf, ppt, pptx, ods, odp, xls, xlsx, csv.

## Когда применять

- RAG-инжест: документ клиента → md → чанкинг.
- Любой «покажи/проанализируй этот документ» в агенте: md дешевле и чище, чем бинарь.
- Конвертация перед поиском/саммаризацией по документу.

## Не подходит

- Сканы и картинки в PDF (нужен OCR — например, Docling).
- Когда нужен layout-точный разбор таблиц сложной вёрстки — anydoc даёт логический markdown, не верстку.
