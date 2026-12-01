# Random Rules Audit Generator

A single-page tool that reads a rules PDF in your browser and draws **5 random rules** to audit, for example at a branch meeting. Each draw produces a ready-to-use audit form with a compliance score.

Built for the ALP (NSW Branch) Rules book, but it works with any PDF whose rules are numbered by section letter (see [How rule detection works](#how-rule-detection-works)).

## Features

- Upload the latest rules PDF each time it's updated. Nothing is hard-coded.
- Choose which sections rules are drawn from (defaults to Section I – Role of a Local Branch).
- Optionally limit the pool to rules containing an obligation (*must / shall / should / will / required*).
- Shows each rule's number, sub-heading, section and page number. Long rules are collapsed behind "Show full rule".
- Audit form per rule: **Compliant / Non-compliant / Not applicable**, plus a notes box for evidence and corrective action.
- Live summary (answered, compliant, non-compliant, % compliance).
- Redraw 5 new rules, copy the results as text, or print / save as PDF.
- Light and dark mode, mobile friendly.

## Privacy

Everything runs client-side. The PDF is parsed in the browser with [pdf.js](https://mozilla.github.io/pdf.js/) and is never uploaded to a server. The page stores nothing between visits.

## Usage

1. Open `index.html` in a browser, or visit the hosted version (see below).
2. Click **Choose a PDF** (or drag the file onto the page).
3. Pick the sections to draw from, or use the **Branch rules only** / **All sections** shortcuts.
4. Click **Draw 5 random rules**.
5. Work through the form at the meeting, then **Copy results** or **Print / save as PDF**.

## Hosting on GitHub Pages

1. Save the page as `index.html` in the root of the repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. After a minute the site is live at `https://<your-username>.github.io/<repo-name>/`.

No build step or dependencies to install. It's one HTML file.

## How rule detection works

The Rules book has two columns per page, so the page reads each column separately, top to bottom. It then looks for:

| Element | Pattern |
|---|---|
| Section start | A line reading `SECTION I`, followed by the section title |
| Rule start | A line beginning with a section letter and number at the column's left edge, e.g. `I.7`, `A.12` |
| Sub-heading | Short, larger-text lines (e.g. "Branch Meetings – In Person") |
| Rule text | Everything after the rule number until the next rule, including sub-clauses `(a)`, `(b)`… |
| End of rules | A `Schedules` or `Index` heading, so schedules, the index and the policies at the back are excluded |

If a rule appears more than once (for example in an index), the longest version is kept.

## Limitations

- The PDF must have selectable text. Scanned image PDFs need OCR first.
- Only rules numbered like `I.7` are detected. Schedules, the index and the harassment / complaint-handling policies are not included.
- Long rules with many sub-clauses (e.g. Branch Secretary duties) are treated as one rule.
- Layout assumptions (two columns, page margins, heading text size) are tuned to the current rulebook. A significant redesign of the PDF may need small changes to the `extract()` function.
- Pages are read in the order they appear, so very large PDFs may take a few seconds to process.

## Customising

All code is in the one HTML file.

| To change… | Edit |
|---|---|
| Number of rules drawn | `picked = p.slice(0, 5)` in `draw()` |
| Default section | `setSecs(sections.I ? ['I'] : ...)` in `buildScope()` |
| Words counted as an obligation | The `/\b(must\|shall\|should\|will\|required)\b/i` regex in `eligible()` |
| Rule-number pattern | The `m` match inside `extract()` |
| Colours and layout | CSS variables at the top of the file (`:root`) |

## Dependencies

- [pdf.js](https://github.com/mozilla/pdf.js) 3.11.174, loaded from cdnjs (`cdnjs.cloudflare.com`). An internet connection is needed on first load unless you vendor the files locally.

## License

Add a license of your choice (e.g. MIT) in a `LICENSE` file.

> **Note:** The rules content itself belongs to its publisher. Don't commit the rulebook PDF to a public repository unless you have permission to redistribute it. The tool doesn't need it in the repo, because users upload their own copy.
