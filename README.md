# Ancient India Decode Lab — Final Study Build

A self-contained, local-first UPSC Ancient History study website organised around R.S. Sharma's *India's Ancient Past*.

## Open the website
Open `index.html` in a modern browser. All study data is bundled locally; no account, API key or server is required. If a browser blocks local scripts, run a simple local static server from this folder (for example `python -m http.server 8000`) and open `http://localhost:8000`.

## Main study modules
- **Overview:** master storyline, high-value connections and official resource desk.
- **Chronology engine:** searchable broad date ranges and period filters.
- **Theme intelligence:** cross-period themes and analytical lenses.
- **Chapter-wise notes:** 33 individually selectable illustrated revision sheets, one per Sharma chapter. Search, choose a chapter and use **Print / Save as PDF** for a separate printable page.
- **Sharma chapter map:** all 33 chapter headings and printed starting pages.
- **Evidence laboratory:** strengths and limitations of source families.
- **Historical atlas:** schematic map and searchable site index.
- **Curated PYQ index:** 11 paraphrased entries, explicitly a starter set rather than a complete archive.
- **Cause-and-effect builder:** multi-causal explanation frameworks.
- **Prelims laboratory:** 33 original chapter-linked practice questions (not actual UPSC PYQs).
- **Mains laboratory:** answer-planning scaffold.
- **My notebook:** local browser notes with Markdown export.

## Chapter-note coverage and provenance
The chapter headings and printed starting pages follow the contents pages of the uploaded R.S. Sharma PDF. Chapter 13's key content was cross-checked against OCR of the uploaded PDF, printed pages 117–129. The other 32 sheets are original UPSC-oriented revision syntheses aligned to the chapter titles and broad historical scholarship; they are not represented as verbatim or exhaustive transcriptions of Sharma's prose. Use each sheet alongside the relevant book chapter and verify contested details against primary/academic sources.

The sheets are deliberately designed as quick-revision pages, not as replacements for the book. The visual layout follows the uploaded handwritten-note reference: colour-coded topic panels, central idea, key points, revision anchors, UPSC application, caution and active recall.

## PYQ accuracy
The PYQ index contains 11 curated, paraphrased records. It is not exhaustive. Prompts are paraphrased; use the linked official UPSC archive to inspect original papers and official keys where available. The 33-item Prelims quiz is original practice material, not an actual UPSC question bank.

## Files
- `index.html` — website shell and views
- `styles.css` — responsive layout and printable handwritten-note sheet styling
- `app.js` — navigation, filters, quiz, notes and print actions
- `data/ancient_india.js` — browser data bundle
- `data/ancient_india.json` — editable structured data
- `SOURCE_NOTES.md` — provenance and limitations

## Official external resources
- UPSC question papers: https://www.upsc.gov.in/exam-documents/question-papers/
- Archaeological Survey of India: https://asi.nic.in/
- NCERT ePathshala: https://epathshala.ncert.gov.in/
- UNESCO World Heritage List: https://whc.unesco.org/en/list/
