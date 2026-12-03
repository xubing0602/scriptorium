# scriptorium

**English** · [简体中文](README.zh-CN.md)

*A scriptorium was the room where a monastery's scribes copied books.*

`translate-book-zh` is an agent skill — a folder with a `SKILL.md` and the scripts it drives — for [Claude Code](https://claude.com/claude-code), [Codex](https://developers.openai.com/codex) and other coding agents. It turns a whole English book — a PDF of several hundred pages, scanned or with a text layer — into a Simplified Chinese edition that reads like a high-quality published translation, for about **$0.2 per 100,000 words** in API fees during off-peak hours.

- **Quality.** Each book gets its own style guide — genre, register, a reference translation to aim for, naming tradition — with a worked example from its own pages, sent with every request. The prompts are written against translationese.
- **Low cost.** About $0.2 per 100,000 words on DeepSeek's cheapest model during off-peak hours (about $0.4 for a 200,000-word book). One chapter is translated and read first, the cost is estimated before the full run, and finished work is never paid for twice.
- **Consistency.** Every recurring name and term is fixed in a glossary before translation starts, so chapter 150 uses the same Chinese as chapter 1. A later volume inherits it.
- **Nothing dropped.** Every chunk is checked for missing paragraphs, missing note markers and Chinese that is too short for its English, and retried — first whole, then paragraph by paragraph. Anything still wrong is listed for you.
- **Review.** An optional second pass sends each draft with its English to an editor prompt that fixes omissions, mistranslations and glossary slips, changing as little as possible.
- **The whole book.** Scans are OCR'd locally; chapters, italics and notes are kept; the notes stay linked. Out come HTML, PDF, Word and Markdown.

You give your agent the PDF. It works out the layout, writes the style guide and the glossary for you to approve, translates chapter 1 for you to read, then the rest.

<p align="center">
  <img src="docs/html-desktop.png" width="720" alt="The HTML edition: table of contents on the left, the translated chapter on the right">
</p>

## Contents

- [What you get](#what-you-get)
- [How it works](#how-it-works)
- [Install](#install)
- [Use](#use)
- [Cost and time](#cost-and-time)
- [Limitations](#limitations)
- [Running the scripts without an agent](#running-the-scripts-without-an-agent)
- [Configuration](#configuration)
- [Repository layout](#repository-layout)

## What you get

For each book, in `out/`:

| File | What it is |
|---|---|
| `<book>.zh.html` | One self-contained page: table of contents, reading typography, notes linked both ways, light and dark themes, readable on a phone, prints cleanly |
| `<book>.zh.pdf` | Printed from the HTML, with a PDF outline and clickable notes |
| `<book>.zh.docx` | Word document with real footnotes and heading styles (navigation pane works) |
| `<book>.zh.md` | Markdown with pandoc footnotes |

A complete example — source PDF, the config and style notes the agent wrote, the glossary, and all four outputs — is in [`examples/lamplighter`](examples/lamplighter).

<p align="center">
  <img src="docs/html-notes.png" width="49%" alt="Endnotes in the HTML edition, the selected note highlighted">
  <img src="docs/html-mobile-dark.png" width="22%" alt="The HTML edition on a phone, dark theme">
</p>

## How it works

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 340}}}%%
flowchart TD
    A["PDF into pdf/<br/>inspect_pdf.py: text layer or scan, type sizes of body and headings"] --> B{text layer?}
    B -- no, a scan --> C["ocr.py: Apple Vision, page by page<br/>each page read at two resolutions, the reading with more lines kept"]
    B -->|"yes"| D
    C --> D["extract.py → book.json<br/>chapters and paragraphs as config.json describes, italics kept, note numbers tied back to the text"]
    D --> E["check.py: paragraphs ending mid-sentence, note markers that don't match, words a scan lost"]
    E -.->|"numbers off: edit config.json"| D
    E --> F["write style.md: genre, register, naming tradition, a worked example<br/>glossary.py drafts the glossary, you review it"]
    F --> G["translate.py --chapters 1<br/>one chapter, read against the English"]
    G -.->|"something systematic: fix style.md or the glossary"| F
    G --> H["translate.py for the whole book, --notes for the notes<br/>every chunk checked and retried, what still fails goes to problems.txt"]
    H --> I["build.py → HTML · PDF · DOCX · MD<br/>check.py --output matches notes to markers"]
```

**1. Look at the PDF.** `inspect_pdf.py` reports whether the file has a text layer or is only page images. For a text PDF it also lists the type sizes in use and how much text is set in each: the body size, the larger sizes of chapter and section headings, the small raised numbers that mark notes. It also lists the large-type lines with their page numbers. The configuration is written from these numbers, not guessed from the look of a page.

**2. Read the scan** (scans only). `ocr.py` renders each page and reads it with Apple Vision, locally and for free. Vision now and then runs two printed lines into one and silently loses part of them, and at which resolution this happens differs from page to page. So every page is read at two resolutions, and the reading with more lines is kept. It also looks in the page image for the printed rule above the footnotes, the most reliable sign of where the notes begin. A two-column book is read one column at a time, so lines from neighbouring columns can't be merged. A sample of pages is read first, then the whole book; a stopped run picks up where it left off.

**3. Extract the structure.** `extract.py` turns the PDF, or its OCR, into `book.json`: sections, chapters with their titles, paragraphs and notes. How to read this particular book is set in `books/<book>/config.json`: page ranges, which type size marks a chapter, where running heads and page numbers sit, how footnotes are numbered. Paragraphs split by a page turn are joined again, running heads and page numbers are dropped, and italics are kept. Each note number in the text is tied to its note as a `[^n]` marker.

**4. Check before paying.** `check.py` measures the extraction. It counts paragraphs that end mid-sentence (a sign that paragraphs are being split or lines lost) and short fragments. It finds note markers with no note, and notes that no marker points to. It flags paragraphs that don't read as English and, for a scan, counts the OCR'd words that never reached `book.json`. When a number is off, the config is adjusted and the extraction runs again. That costs nothing, so the loop continues until the numbers are clean or each remaining finding is understood. A few paragraphs are also read by eye, because some problems only show up that way.

**5. Write the style guide and glossary.** `style.md` describes this one book: what it is and who translated it, and the register of a good Chinese edition, with a published translation to aim for. It also covers who narrates, the transliteration tradition for names, what italics mean, and anything unusual in the layout. It ends with a worked example: real paragraphs from `book.json` and the Chinese they should become. It is sent with every request, and the model follows the example more closely than any rule. `glossary.py` then collects every name and term that recurs in the book: capitalized names, italic words, words carrying diacritics. In a few requests, it asks the model to fix one Chinese rendering for each. You review both and edit them directly. A later volume inherits the glossary of the one before it, and another edition of the same work can be seeded from it.

**6. One chapter first.** `translate.py --dry-run` prints how the book will be split and what it will cost. Then one chapter is translated and built, and you read it against the English. A systematic problem, such as a name, the register or the quotation marks, is fixed in `style.md` or the glossary, and the chapter is translated again. This is the cheapest point to change direction.

**7. The whole book.** Each chapter is cut into chunks of about 1,200 English words at paragraph breaks. A chunk goes out with the style guide, the glossary entries that occur in it, and the end of the previous chunk with its translation, so the text runs on without a seam. Chapters run in parallel, and chunks within a chapter in order. Every reply is checked: the same number of paragraphs, every note marker present, and Chinese not too short for its English. A failing chunk is sent again with its problems named, and paragraphs that still fail are sent one by one. Whatever is still wrong after that is listed in `problems.txt`. Each finished chunk is saved at once, so an interrupted run resumes where it stopped and nothing is paid for twice. The notes are translated the same way afterwards (`--notes`).

**8. Build and check the result.** `build.py` assembles the edition: one HTML page with a table of contents and notes linked both ways, a PDF printed from it, a Word file with real footnotes, and Markdown. `check.py --output` then compares the notes in the finished book with the markers in its text. A note that nothing points to is a marker the model dropped. It also lists any paragraph left in English.

### Why it is built this way

Book-length translation goes wrong in a few predictable ways. Each stage is there to prevent one of them:

| What goes wrong | What prevents it |
|---|---|
| A name is translated three different ways across 150 chapters translated in parallel | A **glossary** is built from the whole book before translation starts and sent with every chunk. You can edit it; a later volume inherits it |
| Every book comes out sounding the same | **`style.md`**: a description of this particular book — genre, register, who narrates, naming tradition, what italics mean — with a worked example made from real paragraphs, inserted into every prompt |
| The model silently drops a sentence or a note marker in a long paragraph | Every chunk is **checked**: paragraph count, every `[^n]` marker, Chinese length against English length. A failing chunk is retried with the problem named, then paragraph by paragraph; anything still wrong is listed in `problems.txt` |
| The PDF's structure is misread: running heads glued into paragraphs, footnotes inside the text, a heading missed | **`inspect_pdf.py`** reads the type sizes and running heads before the config is written; **`check.py`** measures the extraction (paragraphs broken mid-sentence, unresolved notes, text lost at page edges) before any money is spent |
| Money spent on a whole book before anyone has read a page | **One chapter first**, read by you, then the rest. Every run is resumable; finished chunks are never paid for twice |

An optional second pass (`--review`) sends each chunk and its draft to an editor prompt that looks for omissions, mistranslations, glossary slips and translationese, and changes as little as possible.

## Install

Requirements:

- **A coding agent** that can run shell commands: Claude Code, Codex, WorkBuddy, Cursor and the like.
- **Python 3.9+.**
- **An LLM API key**: any OpenAI-compatible API (DeepSeek, OpenAI, Qwen, Kimi, a local server…) or Anthropic. DeepSeek is the suggested choice, for cost.
- **macOS, for scanned PDFs only.** OCR uses Apple Vision through [`ocrmac`](https://github.com/straussmaximilian/ocrmac), locally and for free. PDFs with a text layer work on any system.

```bash
git clone https://github.com/xubing0602/scriptorium.git
pip install -r scriptorium/translate-book-zh/scripts/requirements.txt

# optional: PDF and Word output
python -m playwright install chromium
brew install pandoc          # or apt install pandoc / choco install pandoc
```

Without Playwright or pandoc the PDF and Word files are skipped; HTML and Markdown are always built.

Then put the `translate-book-zh` folder where your agent looks for skills. A symbolic link keeps it up to date with `git pull`:

| Agent | Where the skill goes | How to start it |
|---|---|---|
| Claude Code | `~/.claude/skills/`, or `.claude/skills/` in one project | `/translate-book-zh`, or just ask |
| Codex | `~/.agents/skills/`, or `.agents/skills/` in one project | `$translate-book-zh` (or pick it from `/skills`), or just ask |
| WorkBuddy | `~/.workbuddy/skills/`, then restart WorkBuddy | ask by name; check WorkBuddy's skill list if it doesn't show up |
| Any other agent | nowhere | tell it to read the skill file first (below) |

```bash
# Claude Code
mkdir -p ~/.claude/skills && ln -s "$PWD/scriptorium/translate-book-zh" ~/.claude/skills/translate-book-zh
# Codex
mkdir -p ~/.agents/skills && ln -s "$PWD/scriptorium/translate-book-zh" ~/.agents/skills/translate-book-zh
# WorkBuddy
mkdir -p ~/.workbuddy/skills && ln -s "$PWD/scriptorium/translate-book-zh" ~/.workbuddy/skills/translate-book-zh
```

An agent without skill support can still follow the workflow, since `SKILL.md` is plain instructions. Start your request with:

> Read `/path/to/scriptorium/translate-book-zh/SKILL.md` and follow it. Translate `~/Downloads/middlemarch.pdf` into Chinese.

## Use

Open your agent in an empty folder and ask:

> Translate `~/Downloads/middlemarch.pdf` into Chinese.

> 帮我把这本扫描版的书翻成中文：`~/books/history-of-tea.pdf`

The agent sets up the project folder (`pdf/`, `books/`, a `.env`), checks the PDF, and then stops for you four times. The first is the API key (next section). The other three are choices that are yours and cheap to change early:

1. **`style.md`**: what the book is and how it should read in Chinese: register, a reference translation to aim for, naming tradition, the Chinese title.
2. **The glossary**: the Chinese for every recurring name and term. Edit `books/<book>/glossary.json` directly.
3. **Chapter 1**: read it side by side with the English. Then the rest of the book runs (1–3 hours for a long book; it reports progress and an ETA).

At the end it builds the edition, runs the final checks, and tells you what is left in `problems.txt`, if anything.

Other things you can ask: add the next volume of a series (it inherits the first volume's settings and glossary), re-translate one chapter, run the review pass, rebuild the outputs, or check an existing translation for dropped notes.

### The API key

The translation itself is done by the scripts, which call the LLM API directly with your own key. This key is separate from whatever subscription runs your agent: the agent plans, checks and fixes, and the scripts send the book.

The key goes in the `.env` file in the project folder, which the agent copies from [`assets/env.example`](translate-book-zh/assets/env.example) when it sets the project up. Open it in a text editor and fill in `API_KEY`:

```bash
# DeepSeek (the default; about $0.2 per 100,000 words off-peak). Key from platform.deepseek.com → API keys
PROVIDER=openai
API_KEY=sk-...
BASE_URL=https://api.deepseek.com
MODEL=deepseek-flash

# or Claude (higher cost). Key from console.anthropic.com → API keys
# PROVIDER=anthropic
# API_KEY=sk-ant-...
# MODEL=claude-opus-5
```

For any other OpenAI-compatible provider, keep `PROVIDER=openai` and set `BASE_URL` and `MODEL` to that provider's values. The cost estimate and running cost only know the DeepSeek and Claude models listed in `scripts/common.py` (`PRICE`); add a line there for yours, or the cost is simply not shown.

Type the key into the file yourself rather than pasting it into the chat. The skill tells the agent never to ask for a key or print one, and anything typed in the chat is sent to the agent's own provider. Each project folder has its own `.env`, so keep it out of version control (`.gitignore` it) if the folder is a git repository.

## Cost and time

Estimates for a 200,000-word book (about 600 pages), translation of body text and notes:

| Model | API cost | Notes |
|---|---|---|
| DeepSeek `deepseek-flash` | about $0.4 off-peak (about $0.2 per 100,000 words) | the template's setting; off-peak 16:30–00:30 UTC is half price |
| DeepSeek `deepseek-v4-pro` | about $3 | |
| Claude Opus | $15 or more | more with thinking at high effort |
| any of the above with `--review` | about ×2 | |

The DeepSeek figure is a measured per-word cost; the others are per-token list prices at the time of writing. `translate.py --dry-run` prints an estimate for your book before anything is sent, and the running cost is printed as it goes. A full run takes about one to three hours with the default three chapters in parallel. OCR is free and local, at a few seconds per page.

## Limitations

- **English to Simplified Chinese only.** The prompts are written for Chinese (punctuation, translationese, naming traditions).
- **Scanned PDFs need macOS.** On Linux or Windows, PDFs with a text layer work fully.
- **Latin-script sources.** A scan printed in another script (Devanagari, Greek) cannot be OCR'd; a scan that mixes one in can be filtered (`min_wordlike`).
- **Footnotes at the foot of the page in a text PDF** are not separated by the text extractor (endnotes are). Treating the book as a scan handles them.
- **Layouts vary.** The config has a key for each layout problem met so far (two columns, notes restarting on every page, chapters ending in a colophon instead of starting with a heading), but a new book can still need one more. `check.py` tells you when the extraction is off.
- **Read the result.** The checks catch missing sentences and notes, not every mistranslation. Chapter 1 is read before the full run for this reason.

## Running the scripts without an agent

The pipeline is plain Python; the agent's part is writing `config.json` and `style.md`, judging the checks, and fixing what they find. You can do that yourself. From a project folder:

```bash
S=/path/to/scriptorium/translate-book-zh/scripts
python $S/inspect_pdf.py pdf/book.pdf                 # text or scan? type sizes, running heads
python $S/ocr.py --book book                          # scans only
python $S/extract.py --book book && python $S/check.py --book book
python $S/glossary.py --book book                     # then edit books/book/glossary.json
python $S/translate.py --book book --chapters 1       # read it
python $S/translate.py --book book                    # the rest; --notes for the notes
python $S/build.py --book book
python $S/check.py --book book --output
```

Every script lists all its arguments at the top of the file and in `--help`. The config keys are documented in [`references/config-text.md`](translate-book-zh/references/config-text.md) and [`references/config-scan.md`](translate-book-zh/references/config-scan.md); how to write `style.md` in [`references/style-guide.md`](translate-book-zh/references/style-guide.md).

## Configuration

`.env` in the project folder (template: [`assets/env.example`](translate-book-zh/assets/env.example)):

| Variable | Default | Meaning |
|---|---|---|
| `PROVIDER` | `anthropic` | `openai` for any OpenAI-compatible API (DeepSeek), or `anthropic` |
| `API_KEY` | | your key |
| `BASE_URL` | | `https://api.deepseek.com` for DeepSeek |
| `MODEL` | `claude-opus-5` | e.g. `deepseek-flash`, `deepseek-v4-pro` |
| `THINKING` | `on` | `off` turns off thinking (cheaper, faster) |
| `CONCURRENCY` | `3` | chapters translated in parallel |
| `CHUNK_WORDS` | `1200` | English words per request; lower it if responses are cut off |

Per-book files live in `books/<book>/`: `config.json` (how to read the PDF), `style.md` (how to translate it), `glossary.json` (names and terms). A book can override any of the three shipped prompts with its own `system.md`, `glossary.md` or `review.md`.

## Repository layout

```
translate-book-zh/           the skill — this folder is what goes in your agent's skills folder
  SKILL.md                   the workflow the agent follows
  scripts/                   the pipeline (inspect, ocr, extract, check, glossary, translate, build)
  prompts/                   translation, glossary and review prompts
  references/                config keys for text and scanned PDFs, how to write style.md,
  assets/env.example
examples/
  lamplighter/               a finished example: PDF, config, style.md, glossary, outputs
  ferryman_scan.pdf          a short scanned test book with footnotes
  make_samples.py            regenerates both sample PDFs (their text is original)
docs/                        screenshots
```

## License

[MIT](LICENSE)
