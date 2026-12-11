# Chikitsa minor project report (ADAMAS template)

`thesis.tex` is the minor project report written into the ADAMAS University
template from `Minor project report_template.zip`. It uses the template's own
files, copied unchanged from the zip: `audiss.cls`, `au.jpg`, and the two
style files the class requires (`setspace.sty`, `atbeginend.sty`). The layout
(title page, certificate, acknowledgement, declaration, abstract, table of
contents, list of tables, list of figures, abbreviations, notation, chapters
1 to 5, conclusion, future scope, appendix, references) follows the sample
`thesis.tex` in the zip. The content is from `../report.md`, checked against
the code in `../app` and `../server`, and updated for a manual live run of
the app on a phone: two Hinglish chats (cough at 20:02, ginger-allergy
follow-up at 20:03) are reported in section 5.4 with a live-test table and
screenshot figure. Screenshot PNGs belong in `figures/` (see
`figures/README.md`); until they are copied in, the figure shows labelled
placeholders and the report still compiles. `thesis.pdf` is compiled from
this source.

An earlier draft (`main.tex`, a hand-made lookalike built on the standard
report class) has been replaced by this version.

## Before you submit

The student and guide macros at the top of `thesis.tex` are filled in:

- `\studentA`: MD. Samiul Islam (Roll No. UG/02/BTCSE/2023/034)
- `\studentB`: Sourish Samanta (Roll No. UG/02/BTCSE/2023/060)
- `\studentC`: Aviroop Pal (Roll No. UG/02/BTCSE/2023/061)
- `\guidename` / `\guidedesignation`: Dr. Bodhi Chakraborty (Mentor),
  also shown as Project Coordinator on the certificate page.

The HOD name on the certificate page (Dr. Sajal Saha) is carried over from
the template sample. Update it in `thesis.tex` if the college assigns a
different name.

## Compile

With a local TeX installation (TeX Live or MiKTeX), from this folder:

```bash
pdflatex thesis.tex
bibtex thesis
pdflatex thesis.tex
pdflatex thesis.tex
```

or `latexmk -pdf thesis.tex`. On Overleaf, upload this folder, set the main
document to `thesis.tex`, and use the pdfLaTeX compiler. Keep `audiss.cls`,
`au.jpg`, `atbeginend.sty` and `setspace.sty` next to `thesis.tex`; without
them the class or logo will not be found.

Two small changes from the zip sample were needed for current TeX: the
obsolete `times`/`t1enc` packages are replaced by `mathptmx` with T1 font
encoding, and the declaration signature grid uses minipages because the
sample's tabular layout does not compile. Nothing else about the class or
page layout was changed.

## Writing changes (humanizer pass)

The prose was rewritten in plain, first-person-plural academic English and
then checked for AI-writing tells. In practice that meant: short sentences
next to long ones, concrete numbers instead of praise ("19 records", "0.85 /
0.15", "10-second timeout"), no em dashes, no bolded inline-header lists, no
inflated words (no "pivotal", "delve", "testament", "showcase" and similar),
plain "is/are/has" instead of "serves as", and no generic upbeat ending. The
conclusion says what to fix first and why the Hindi emergency gap comes
first. Claims that could not be checked without a Gemini API key are stated
as unproven rather than smoothed over.

## What was checked against the code

- 8 remedies (`rem-1` to `rem-8`), 6 tips, 5 ingredient records in the CSVs.
- 30 JavaScript files, 44 tracked files at commit `4e49847`.
- Hybrid retrieval weights 0.85 / 0.15, `RAG_TOP_K=4`, `RAG_MIN_SCORE=0.52`,
  768-dimensional embeddings, chunking at 900 characters with 150 overlap.
- All 11 server JavaScript files pass `node --check` (Node v24.14.0);
  `app/package.json`, `server/package.json` and `app/app.json` parse.
- The app was also run live on a phone (screenshots at 20:02 and 20:03):
  the Hinglish cough reply and the ginger-allergy follow-up were checked
  against `remedies.csv` rows `rem-1` and `rem-4`. That manual run found
  one mismatch worth fixing: the allergy reply drops ginger in prose,
  but the `rem-4` card record still lists ginger. No systematic accuracy
  or latency numbers were measured, and the emergency/off-topic cases
  were not part of the screenshot set, so Chapter 5 says so openly
  instead of quoting accuracy numbers.
