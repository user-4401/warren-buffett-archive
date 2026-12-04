# Warren E. Buffett Communications Archive (1951–2026)

A structured, self-contained Markdown repository of Warren E. Buffett's public communications across his 75-year investing and business career (1951–2026): Buffett Partnership letters, Berkshire Hathaway annual shareholder letters, annual shareholders meeting transcripts, special letters and manager memos, philanthropic pledges and Thanksgiving letters, broadcast and print interviews, published essays and op-eds, university lectures, and congressional testimony.

## Repository Statistics

- **Total Documents:** 280 Markdown files
- **Total Word Count:** 3,290,267 words
- **Total Size (Markdown):** 18.1 MB
- **Time Span:** 1951–2026 (from Buffett's December 1951 *Commercial & Financial Chronicle* article on GEICO through his final November 16, 2026 Thanksgiving letter)
- **Format:** Clean UTF-8 Markdown (`.md`) with standardized YAML frontmatter on every file
- **Machine-Readable Index:** [`CATALOG.json`](CATALOG.json) and [`CATALOG.md`](CATALOG.md)

## Directory Structure

| Directory | Description | Span | Files | Words |
| --- | --- | --- | ---: | ---: |
| [`01-partnership-letters/`](01-partnership-letters/) | Buffett Partnership, Ltd. Letters (1956–1970) | 1956–1970 | 33 | 79,079 |
| [`02-shareholder-letters/`](02-shareholder-letters/) | Berkshire Hathaway Annual Shareholder Letters (1965–2024) | 1965–2024 | 60 | 561,782 |
| [`03-special-letters-and-memos/`](03-special-letters-and-memos/) | Special Letters, Memos & Philanthropic Statements (1975–2026) | 1975–2026 | 29 | 38,294 |
| [`04-annual-meetings/`](04-annual-meetings/) | Berkshire Hathaway Annual Shareholders Meeting Transcripts (1994–2026) | 1994–2026 | 33 | 1,501,244 |
| [`05-interviews/`](05-interviews/) | Television, Broadcast & Print Interviews (1999–2026) | 1999–2026 | 90 | 908,345 |
| [`06-essays-and-op-eds/`](06-essays-and-op-eds/) | Essays, Articles & Op-Eds (1951–2018) | 1951–2018 | 15 | 38,625 |
| [`07-speeches-and-testimony/`](07-speeches-and-testimony/) | University Lectures, Q&A Sessions & Congressional Testimony (1991–2015) | 1991–2015 | 20 | 162,898 |

## Metadata Schema (YAML Frontmatter)

Every `.md` file begins with standardized YAML frontmatter for programmatic indexing, search, Obsidian vaults, or LLM/RAG pipelines:

```yaml
---
title: "Document Title"
author: "Warren E. Buffett"
date: "YYYY-MM-DD"
year: YYYY
category: "partnership-letter | shareholder-letter | special-letter | special-memo | annual-meeting | interview | essay | op-ed | speech | testimony"
source: "Primary Publisher or Archive Name"
source_url: "https://..."
word_count: 12345
---
```

## Notes on Coverage & Verification

- **Complete Core Canons:** Includes all 33 Buffett Partnership, Ltd. documents (1956–1970), all 60 Berkshire Hathaway annual shareholder letters written by Warren Buffett (1965–2024; Greg Abel authored the 2025 letter after assuming the CEO role on January 1, 2026), and all 33 consecutive Berkshire Hathaway Annual Shareholders Meeting transcripts (1994–2026, covering the complete era of recorded meetings).
- **2025–2026 Final Communications:** Includes the May 2025 CEO succession release, November 2025 ("Going Quiet") and November 2026 final Thanksgiving letters, September 2026 Chairman Emeritus letter, the March 2026 and July 2026 CNBC interviews, and the May 2, 2026 Annual Meeting transcript and sideline interview.
- **Fox Business Network Interviews (2007–2019):** Includes 28 Fox Business interviews hosted primarily by Liz Claman (debut excerpts, annual post-AGM broadcasts with Charlie Munger and Bill Gates, *50 Years of Berkshire*, *Warren Buffett's America*, Precision Castparts, and GLIDE charity lunch / birthday interviews), compiled from published transcript excerpts, Internet Archive TV News Archive broadcast closed captions, and transcribed broadcast video recordings.
- **Primary English Sources Only:** Every file was retrieved from verified primary or authoritative English-language archives (including `berkshirehathaway.com`, `berkshireletters.com`, `cnbc.com`, `sec.gov`, `givingpledge.org`, `rbcpa.com`, `thinkersarchive.com`, `good-investing.net`, `archive.org`, and institutional reprints). Machine-translated sources and paywalled stubs were excluded.
- **Historical Context:** Some older documents (such as the 2005 UCLA/USC student Q&A) were digitized via OCR from archival PDFs and may contain minor typographical artifacts; university student Q&As from 2005–2015 reflect contemporaneous attendee transcripts/notes archived by Redfield, Blonsky & Starinsky.

## Quick Usage

- **Browse the full index:** Open [`CATALOG.md`](CATALOG.md).
- **Full-text search (CLI):**
  ```bash
  rg -i "margin of safety" 01-partnership-letters/ 02-shareholder-letters/
  ```
- **Load in Python:**
  ```python
  import json
  catalog = json.load(open("CATALOG.json"))
  print(catalog["total_documents"], catalog["total_words"])
  ```
