# Systematic Review Trail

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.XXXXXXX.svg)](https://doi.org/10.5281/zenodo.XXXXXXX)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![Version](https://img.shields.io/badge/version-1.0.0-informational)

**A free web tool that guides a systematic literature review (SLR) step by step, from the research question to the research agenda, with a structured log of every use of artificial intelligence for the final disclosure statement.**

Use it online: <https://garagemdeinovacao.com.br/ferramentas/rsl/en/>

The Systematic Review Trail is the English version of the *Trilha da Revisão Sistemática* ([Portuguese repository](https://github.com/lararaposo/trilha-revisao-sistematica) · [DOI 10.5281/zenodo.24587204](https://doi.org/10.5281/zenodo.24587204)). It was developed by Prof. [Larissa Raposo](https://www.linkedin.com/in/lararaposo/) for the course *Using AI in systematic literature reviews: applications, limits and good practices in scientific research*, and was built for literature reviews in the applied social sciences. At each stage it explains what to do, shows how AI can help ethically (with ready-to-copy prompts and links to tools), states what should not be delegated to AI and logs each use. At the end it generates the report, a draft of the methodology section, the AI use statement and the reference list.

> **Privacy.** The tool runs entirely in the browser. Project content is never sent to any server: progress is saved in the browser's `localStorage` and can be exported as a `.json` backup. The published version may record aggregate usage statistics with Google Analytics 4 (visits, projects started, stages visited, files downloaded) **only with the visitor's consent**, and never sends anything the user types. To disable analytics in your own copy, set `GA_ID` to `G-XXXXXXXXXX` in `index.html`.

---

## Contents

- [Features](#features)
- [User guide](#user-guide)
- [The ten stages](#the-ten-stages)
- [AI use log and traffic light](#ai-use-log-and-traffic-light)
- [Files generated](#files-generated)
- [Architecture](#architecture)
- [Running and deploying](#running-and-deploying)
- [Data format](#data-format)
- [Methodological foundations](#methodological-foundations)
- [Limitations](#limitations)
- [How to cite](#how-to-cite)
- [License and contact](#license-and-contact)

---

## Features

- **Guided path in ten stages**, with a side menu to return to any stage.
- **Research question frameworks:** CIMO (Denyer, Tranfield & van Aken, 2008) and SPICE (Booth, 2006), with hints and examples for each element, or a free-form question.
- **Protocol choice:** SPAR-4-SLR (Paul et al., 2021) or PRISMA 2020 (Page et al., 2021), with a summary table and a selection flow diagram labelled for the chosen protocol.
- **Search log** per database (Scopus, Web of Science and others): string, fields, date and number of records, plus period, languages, document types and complementary search.
- **Automatic selection flow diagram** and **Cohen's kappa** from the 2×2 agreement table between reviewers, interpreted according to Landis & Koch (1977).
- **Optional bibliometric and lexicometric analyses**, recording software, techniques, parameters, clusters or classes and interpretation.
- **Coding matrix** based on theoretical frameworks (IMO, ADO, 6W) or open coding, with a codebook, `.xlsx`/`.csv` import and export.
- **Research agenda** organised with TCCM (Theory, Context, Characteristics, Methodology).
- **AI use log** at the end of each stage, with a traffic-light colour suggested from the purpose.
- **Generated texts:** full report, methodology draft and AI use statement.
- **References** in APA 7, built from the methods and tools actually used.
- **Example project** with fictitious data.
- **Backup and restore** as `.json`.
- **No external JavaScript dependencies:** `.xlsx` reading and writing (ZIP/XML, CRC-32) is implemented in the file itself.

## User guide

1. On the home page, click **Start my project** (or **See an example project** to explore a fictitious, completed review).
2. Fill in the stages in order, from the question to the report. Each stage has a guide with what AI can do, ready-to-copy prompts, links to tools and what should stay with you.
3. At the end of each stage, say whether you used AI. If you did, log the use (tool, version, date, purpose, prompt, data entered, how the output was used and how a person verified it). If not, mark **No** and move on.
4. At the coding stage, fill in the matrix in the tool, or download the `.xlsx`/`.csv` template, fill it in a spreadsheet and import it back.
5. At stage 10, check what is missing, review the AI use statement and the methodology draft, and download the files.
6. Use **Backup (.json)** at the top of the page to keep a copy or continue on another computer. **Open backup** restores a project (and replaces what is saved in that browser).
7. **How to cite** at the top of the page shows the citation and a button to copy it.

> Clearing your browser data deletes the saved project. Make regular backups.

## The ten stages

| # | Stage | What is recorded | SPAR-4-SLR · PRISMA 2020 |
|---|---|---|---|
| 01 | Project | Title, authors, field, start date, aim, person responsible for the AI log | Before the protocol · Planning |
| 02 | Research question | Framework (CIMO, SPICE or none), question, objectives | Assembling · Identification · Items 3–4 |
| 03 | Protocol | SPAR-4-SLR or PRISMA 2020, registration (e.g., OSF), domain, source type and quality, team | 3 stages and 6 sub-stages · Item 24 |
| 04 | Search | Databases, strings, fields, dates, numbers, limits, complementary search | Assembling · Acquisition · Items 6–7 |
| 05 | Selection | Eligibility criteria, flow counts, exclusion reasons, reviewers, kappa | Arranging · Purification · Items 5, 8, 16 |
| 06 | Bibliometric analysis | Data source, software, performance and mapping techniques, clusters, findings | Assessing · Evaluation · Item 13 |
| 07 | Lexicometric analysis | Corpus, preparation, software, techniques, classes, interpretation | Assessing · Evaluation · Item 13 |
| 08 | Coding and synthesis | Frameworks, codebook, extraction matrix, synthesis | Arranging + Assessing · Items 9–10, 13 |
| 09 | Research agenda | Gaps and future research by TCCM | Assessing · Item 23 |
| 10 | Report and statement | Pending items, limitations, funding, AI statement, methodology, downloads | Reporting · Items 1–2, 23–27 |

## AI use log and traffic light

For each use of AI, the Trail asks for six essential fields: **tool**, **version or model**, **date**, **purpose**, **what the AI did and the extent of its contribution**, and **how a person verified the output**. These are what Springer Nature, the COPE position statement on authorship and AI tools, and the ICMJE Recommendations ask authors to disclose. Optional fields sit under **More details**: prompt, how the output was used, data entered, person responsible and type of AI (filled in automatically as predictive when the purpose is assisted screening). A warning about confidential or under-review material always appears under the log.

| Colour | Meaning | Examples |
|---|---|---|
| 🟢 Green | Supporting, low-risk use. Good practice is to disclose it anyway. | Language editing; translation; synonyms for the search; help with code. |
| 🟠 Amber | Substantive use. Requires documented human verification and a detailed disclosure. Verification cannot be delegated to another AI. | Building the search string; searching in AI tools (Elicit, Consensus, Scite); assisted screening; data extraction. |
| 🔴 Red | Not accepted by major research-integrity and publishing guidelines. | References not checked at the source; results not grounded in the studies; AI as author; AI-generated figures; uploading confidential or under-review material. |

The colour is a suggestion. Always check the policy of your target journal, funder and institution.

## Files generated

| File | Content |
|---|---|
| `report-<project>.txt` | Full review report |
| `methodology-<project>.txt` | Editable draft of the methodology section |
| `ai-statement-<project>.txt` | AI use statement |
| `ai-log-<project>.csv` | Log of every AI use |
| `references-apa-<project>.txt` | References in APA 7 |
| `matrix-<project>.csv` / `.xlsx` | Completed coding matrix |
| `template-matrix-<project>.csv` / `.xlsx` | Empty matrix template, to fill in outside the tool and import |
| `trail-<project>-<date>.json` | Full project backup |

CSV files are UTF-8 with BOM and comma separators.

## Architecture

The Trail is a **single-page application in one HTML file**, with no build step, no framework and no application server.

```
.
├── index.html     # complete application: HTML, CSS and JavaScript inline
├── README.md
├── CHANGELOG.md
├── CITATION.cff   # citation metadata (GitHub and Zenodo)
├── .zenodo.json   # Zenodo deposit metadata
└── LICENSE
```

The JavaScript (a strict-mode IIFE) is organised into: reference content (`STEPS`, `QFW`, `CFW`, `FINS`, `SEM`, `GUIA`, `REFS`), state (`blank()`, `merge()`, `touch()`, saved in `localStorage` under `trilha-revisao-en:v1`), form helpers, calculations (`kappa()`, `flow()`), text generation (`metodologia()`, `declaracao()`, `buildMD()`, `buildRefs()`), spreadsheets (`buildXlsx()`, `readXlsx()`, `parseCSV()`), interface (`render()`, hash routing) and files (`offerFile()`, `importFile()`). Variable names are in Portuguese because the code is shared with the Portuguese version.

External dependencies: Google Analytics (`gtag.js`), loaded only with a configured `GA_ID` and the visitor's consent, and the League Spartan, Didact Gothic and IBM Plex Mono fonts from Google Fonts. Without them, the tool works normally with system fonts.

## Running and deploying

No installation. Open `index.html` in a modern browser, or serve the folder locally:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

To publish it, copy `index.html` to any static host: GitHub Pages (*Settings → Pages*, branch `main`, root folder), your own server, Netlify, Vercel or Cloudflare Pages.

## Data format

A project is a JSON object with `version: 1` and the sections `meta`, `pergunta`, `protocolo`, `busca`, `selecao`, `bibliometria`, `lexicometria`, `codificacao`, `agenda`, `relatorio` and `ia` (AI use log by stage). The backup file has exactly this format; import only accepts files with `version: 1` and a `meta` block.

## Methodological foundations

- Booth, A. (2006). Clear and present questions: Formulating questions for evidence based practice. *Library Hi Tech, 24*(3), 355–368. https://doi.org/10.1108/07378830610692127
- Callahan, J. L. (2014). Writing literature reviews: A reprise and update. *Human Resource Development Review, 13*(3), 271–275. https://doi.org/10.1177/1534484314536705
- Cohen, J. (1960). A coefficient of agreement for nominal scales. *Educational and Psychological Measurement, 20*(1), 37–46. https://doi.org/10.1177/001316446002000104
- COPE Council. (2023). *COPE position statement: Authorship and AI tools*. Committee on Publication Ethics. https://publicationethics.org/cope-position-statements/ai-author
- Denyer, D., Tranfield, D., & van Aken, J. E. (2008). Developing design propositions through research synthesis. *Organization Studies, 29*(3), 393–413. https://doi.org/10.1177/0170840607088020
- Donthu, N., Kumar, S., Mukherjee, D., Pandey, N., & Lim, W. M. (2021). How to conduct a bibliometric analysis: An overview and guidelines. *Journal of Business Research, 133*, 285–296. https://doi.org/10.1016/j.jbusres.2021.04.070
- Ilgen, D. R., Hollenbeck, J. R., Johnson, M., & Jundt, D. (2005). Teams in organizations: From input-process-output models to IMOI models. *Annual Review of Psychology, 56*, 517–543. https://doi.org/10.1146/annurev.psych.56.091103.070250
- International Committee of Medical Journal Editors. (n.d.). *Recommendations for the conduct, reporting, editing, and publication of scholarly work in medical journals*. https://www.icmje.org/recommendations/
- Landis, J. R., & Koch, G. G. (1977). The measurement of observer agreement for categorical data. *Biometrics, 33*(1), 159–174. https://doi.org/10.2307/2529310
- Page, M. J., et al. (2021). The PRISMA 2020 statement: An updated guideline for reporting systematic reviews. *BMJ, 372*, n71. https://doi.org/10.1136/bmj.n71
- Paul, J., & Benito, G. R. G. (2018). A review of research on outward foreign direct investment from emerging countries, including China. *Asia Pacific Business Review, 24*(1), 90–115. https://doi.org/10.1080/13602381.2017.1357316
- Paul, J., Lim, W. M., O'Cass, A., Hao, A. W., & Bresciani, S. (2021). Scientific procedures and rationales for systematic literature reviews (SPAR-4-SLR). *International Journal of Consumer Studies, 45*(4), O1–O16. https://doi.org/10.1111/ijcs.12695
- Paul, J., & Rosado-Serrano, A. (2019). Gradual internationalization vs born-global/international new venture models: A review and research agenda. *International Marketing Review, 36*(6), 830–858. https://doi.org/10.1108/IMR-10-2018-0280
- Springer Nature. (n.d.). *AI guidance for researchers, editors and reviewers*. https://group.springernature.com/gp/group/ai/ai-guidance-for-researchers-editors-reviewers

Companion tool: Raposo, L. (2026). *Script completo para análise bibliométrica no R com Bibliometrix* [Complete script for bibliometric analysis in R with Bibliometrix] [Computer software]. Zenodo. https://doi.org/10.5281/zenodo.23069611 — repository: https://github.com/lararaposo/bibliometria_compilacao-e-exportacao (interface and output file names in Portuguese).

## Limitations

- Data stays in one browser on one computer. There is no sync or simultaneous collaboration; share the `.json` backup instead.
- The tool does **not** run searches, screening or analyses: it guides, records and documents. Bibliometric and lexicometric analyses are done in external software (Bibliometrix, VOSviewer, IRaMuTeQ, etc.).
- Generated texts (methodology, statement, report) are **drafts** and must be reviewed by the authors.
- The examples, suggested databases and guidance were designed for the applied social sciences. In other fields, such as health, adapt the stages to that field's protocols.
- The traffic-light colour is a suggestion and does not replace the policies of journals, funders and institutions.

## How to cite

If you use the Trail in research, teaching or publications, please cite:

> Raposo, L. (2026). *Systematic Review Trail: A web tool for systematic literature reviews with AI-use logging* (Version 1.0.0) [Computer software]. Zenodo. https://doi.org/10.5281/zenodo.XXXXXXX

The tool also has a **How to cite** button with a copy option. GitHub's **Cite this repository** button (from [`CITATION.cff`](CITATION.cff)) generates APA and BibTeX.

## License and contact

Code released under the MIT License. See [`LICENSE`](LICENSE).

**Larissa Raposo** · PhD in Business Administration (PPGA ESPM) · ORCID [0000-0001-8405-1224](https://orcid.org/0000-0001-8405-1224) · [LinkedIn](https://www.linkedin.com/in/lararaposo/)

Suggestions and bug reports: open an [issue](../../issues).
