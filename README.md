# Legal Text Diff — Legislative Transparency Demo

An interactive, side-by-side diff viewer and per-law change summary for Slovenian amending and omnibus legislation.

## Motivation

Omnibus and amending bills (*novele*) frequently modify dozens of articles across multiple existing laws using dense legal-drafting instructions (*"In Article 40, the third, fourth, and fifth paragraphs are deleted; the former sixth paragraph becomes the third paragraph..."*). Reading an amending act in isolation makes it difficult for citizens, journalists, and legal practitioners to quickly see what actually changes in the law.

This tool aims to make legislative changes **transparent and immediately readable** by:

- **Reconstructing consolidated texts** for every amended article (handling full replacements, inline word/paragraph edits, deletions, new insertions, and tables).
- **Displaying side-by-side comparisons** with the **proposed new text on the left** and the **currently active text on the right**, highlighting exact additions and deletions while keeping the original amending clause expandable for verification.
- **Providing per-law executive summaries** that outline the main substantive changes for each affected law, linking directly to the corresponding article diffs.

## What Is Shown in This Demo

The published page (`index.html`) is a self-contained static snapshot demonstrating the tool on a real Slovenian omnibus law:

- **Example Act:** *Zakon o interventnih ukrepih za razvoj Slovenije (ZIURS)*
- **Scope:** 10 amended laws (37 amendments) and 5 temporary derogations, compared against currently active consolidated texts from the [Legal Information System of the Republic of Slovenia (PISRS)](https://pisrs.si).
- **Features:**
  - Navigation by affected law and article, with search and operation filters (*Replacements, Partial Edits, New Articles, Deletions, Annexes, Temporary Derogations*).
  - Per-law overview pages with executive summaries and clickable article links.
  - Side-by-side and unified inline diff views, a *changes-only* filter, collapsible paragraph/table blocks, and direct links to source acts on PISRS.

## Transparency & Disclaimer

- **Statutory source data:** Active baseline texts are sourced from public consolidated legislation published on [PISRS](https://pisrs.si). Where an annex is published only as an external attachment on PISRS (e.g., VAT annexes), the original amending clause is shown alongside a link to the official source.
- **AI-generated summaries:** Per-law executive summaries are generated automatically by an open-weights large language model (`Qwen3.8-27B`) strictly for informational purposes. They do **not** constitute legal advice or an official interpretation — always consult the original legislative text and the side-by-side article comparison for authoritative review.
