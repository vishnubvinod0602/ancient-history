# Ancient India Decode Lab — Self-study UPSC Build

A local-first Ancient India learning website designed for a learner who has **not read R.S. Sharma**. The primary study path follows the 33 chapters and the 273 subheadings listed in the uploaded edition of R.S. Sharma's *India's Ancient Past*. The website combines chapter-wise visual notes, guided lessons, chronology, source criticism, a georeferenced site atlas, practice and answer-writing tools.

## Open the website
1. Extract the ZIP while preserving the folder structure.
2. Keep `data/` beside `index.html`.
3. Open `index.html` in a modern browser. If local-file restrictions or external map tiles prevent features from loading, start a local server in this folder with `python -m http.server 8000` and visit `http://localhost:8000`.

## Primary learning path
- **Chapter-wise visual study notes:** all 33 chapters, following the actual book subheadings in their original order. The chapter selector opens a poster-style revision sheet. Chapter 13 has subheading-specific explanatory notes; the other chapters combine their subheading list with the existing chapter revision points and course lessons.
- **R.S. Sharma chapter map:** chapter title, printed starting page, original subheading list, chapter decoding lens and a direct link to the visual sheet.
- **Guided concept lessons:** 13 supplementary cross-chapter modules with explanatory lesson cards, UPSC focus, Mains prompts and common errors. These supplement rather than replace the book-ordered chapter path.

## Additional UPSC tools
- **Chronology engine:** searchable broad date ranges and period filters.
- **Cross-chapter themes:** supplementary comparisons and analytical lenses; not the primary chapter structure.
- **Evidence laboratory:** strengths and limitations of archaeological, epigraphic, numismatic and literary evidence.
- **Historical atlas:** 49 georeferenced site / locality markers on an OpenStreetMap basemap. UNESCO, ASI, National Monuments Authority, government and academic references are used where available. Other markers are explicitly labelled approximate point locators. A marker is not the full archaeological footprint; ancient political boundaries are not drawn as exact polygons.
- **Curated PYQ index:** 11 paraphrased entries, a starter set rather than an exhaustive archive.
- **Cause-and-effect builder:** multi-causal explanation frameworks.
- **Prelims laboratory:** 33 original chapter-linked practice questions, not actual UPSC PYQs.
- **Mains laboratory:** answer-planning scaffold.
- **My notebook:** local browser notes with Markdown export.

## Source boundaries and accuracy
- Chapter names, printed starting pages and 273 subheadings were transcribed from the Contents pages (PDF pages 10–14) of the uploaded R.S. Sharma PDF. OCR typos were normalised where clear; sequence is retained.
- The uploaded PDF is image-based. Chapter 13's explanatory notes were cross-checked against OCR of printed pages 117–129. The remaining chapter sheets are UPSC-oriented syntheses aligned with the source's subheadings, not exhaustive page-by-page extractions or verbatim reproductions of Sharma's prose.
- The 13 guided modules provide standalone explanations for core processes and evidence. Where a chapter sheet has no subheading-specific bullet, it provides the exact book heading and a study focus; use the guided lessons and the cited source material to deepen it.
- Dates and historical interpretations may be debated. The site distinguishes secure evidence, approximate chronology and interpretive caution rather than presenting every traditional date as fact.
- The map is for study orientation. UNESCO property coordinates are used for listed sites where available; ASI / NMA / government / academic references are used for selected other sites. Remaining markers are approximate site or town locators, not surveyed archaeological boundaries.

## PYQ provenance
The PYQ index contains 11 curated, paraphrased records. It is not exhaustive. Prompts are paraphrased; use the linked official UPSC archive to inspect original papers and official keys where available. The 33-item Prelims quiz is original practice material, not an actual UPSC question bank.

## Files
- `index.html` — website shell and views
- `styles.css` — responsive layout and printable chapter-note styling
- `app.js` — navigation, filters, quiz, atlas, notes and print actions
- `data/ancient_india.js` — browser data bundle
- `data/ancient_india.json` — editable structured data
- `SOURCE_NOTES.md` — provenance and limitations

## Official / research references
- UPSC question papers: https://www.upsc.gov.in/exam-documents/question-papers/
- Archaeological Survey of India: https://asi.nic.in/
- National Monuments Authority: https://www.nma.gov.in/
- NCERT ePathshala: https://epathshala.ncert.gov.in/
- UNESCO World Heritage List: https://whc.unesco.org/en/list/
- UNESCO site map records: https://whc.unesco.org/en/list/0138/maps/ ; https://whc.unesco.org/en/list/1645/maps/ ; https://whc.unesco.org/en/list/0139/maps/ ; https://whc.unesco.org/en/list/524/maps/ ; https://whc.unesco.org/en/list/1502/maps/
