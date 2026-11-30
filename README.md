# Jake's Resume–Inspired LaTeX Template

A modular, adaptive LaTeX résumé/CV template inspired by Jake's Resume. Designed for a compact, single-page résumé without manual trial and error: the default layout automatically chooses font sizes, leading and vertical spacing from a bounded set of profiles. It retains all content if a single page is not feasible.

[![Download PDF](https://img.shields.io/badge/Preview-PDF-red?style=for-the-badge&logo=adobeacrobatreader)](./resume.pdf)
[![Build](https://github.com/LPiccirillo/jakes-resume-inspired-latex-template/actions/workflows/latex.yml/badge.svg)](https://github.com/LPiccirillo/jakes-resume-inspired-latex-template/actions/workflows/latex.yml)

**[View the compiled example](./resume.pdf)** · [Getting started](#getting-started) · [Adaptive layout](#adaptive-layout) · [Command reference](#command-reference) · [Troubleshooting](#troubleshooting)

## Features

- Automatic single-page fitting: fourteen typography/spacing profiles, with a preference for larger readable fonts before reducing the type size.
- Content and layout separated into a single main `.tex` file and a reusable `.sty` package.
- A4 by default; US Letter supported. Wrapping entry headings and clickable contact/project links.
- Optional publications with APA formatting and Biber; optional plain text contacts and a linear, ATS-oriented layout.
- Optional handwritten signature intentionally overlaid on the typed name; no image embedded by default.
- Selectable PDF text, Unicode mappings and document metadata.
- Detailed English source comments, a regression test suite and automatic PDF builds on GitHub.

## Project structure

```text
.
├── .github/workflows/latex.yml  # Build, regression tests, publish preview
├── .gitignore                  # Ignore generated LaTeX/editor files
├── .latexmkrc                  # Allow adaptive compilation to converge
├── resume-LaTeX-template.tex   # Main document: edit your information here
├── resume-style.sty            # Layout, commands and adaptive search
├── references.bib              # Fictional publication examples
├── image/
│   └── handwritten_signature.png  # Generic sample signature
├── tests/
│   └── smoke.py                 # Isolated regression fixtures and checks
├── resume.pdf                  # Compiled example, tracked for preview
├── LICENSE
└── README.md
```

## Getting started

### Requirements

Use a recent TeX distribution such as [TeX Live](https://tug.org/texlive/) (including [TinyTeX](https://yihui.org/tinytex/)) or [MiKTeX](https://miktex.org/). The tested compiler is **pdfLaTeX**; XeLaTeX and LuaLaTeX are not supported by this package. A current distribution is recommended; the package uses modern LaTeX hooks and pdfTeX primitives. The local release tests use TeX Live 2025, latexmk 4.86 and Biber 2.20. The template does not require Python for normal document compilation.

| Tool or package | Purpose |
| --- | --- |
| pdfLaTeX, `extarticle`, `iftex` | Document class and compiler |
| `latexmk` | Automatically repeat compilation until the layout and references converge |
| `fontenc`, `lmodern`, `babel` | Latin Modern fonts, encoding, language and hyphenation |
| `geometry`, `titlesec`, `enumitem`, `tabularx`, `graphicx`, `hyperref` | Page layout, lists, wrapping entries, graphics and links |
| `fontawesome5` | Optional contact icons (not loaded with `noicons` or `ats`) |
| `csquotes`, `biblatex`, `biblatex-apa`, Biber | Optional publications (not loaded with `nobibliography`) |

These are the direct dependencies; a TeX package manager resolves their transitive dependencies. Keep Biber and BibLaTeX versions compatible by updating them through the same distribution.

### Download and compile

1. Download this repository as a ZIP or clone it:

   ```sh
   git clone https://github.com/LPiccirillo/jakes-resume-inspired-latex-template.git
   cd jakes-resume-inspired-latex-template
   ```

2. Open `resume-LaTeX-template.tex` in a LaTeX editor. Keep the style file and other project files together.
3. Replace the sample content, then build from the repository root:

   ```sh
   latexmk -pdf -no-shell-escape -file-line-error -halt-on-error -interaction=nonstopmode resume-LaTeX-template.tex
   ```

The output is `resume-LaTeX-template.pdf`. The tracked `resume.pdf` is the example preview, not the local build target. No shell escape is needed. Configure your editor to use **latexmk with pdfLaTeX** and Biber for publications; a single pdfLaTeX run is not sufficient to guarantee the final adaptive layout.

For a manual build, run `pdflatex resume-LaTeX-template.tex`, then `biber resume-LaTeX-template` if publications are enabled and requested, and repeat pdfLaTeX until the `Adaptive layout changed` warning and reference warnings disappear. The number of runs depends on the content. Run Biber again if the log requests it. On TinyTeX, missing packages can be installed through R, for example `tinytex::tlmgr_install(c("latexmk", "fontawesome5", "biblatex-apa", "biber"))`. Check that the actual `latexmk` executable is available and working (`latexmk -v`); on Windows it may also require Perl. Use the same TeX distribution in the editor and terminal.

To clean old auxiliary files and rebuild from scratch:

```sh
latexmk -C resume-LaTeX-template.tex
latexmk -pdf -no-shell-escape -halt-on-error resume-LaTeX-template.tex
```

## Customization

Edit the main file rather than rewriting the style. Delete a whole section (heading and content) if it is not relevant. Keep complete entry commands inside their enclosing list. Use `{}` for unused required arguments; comments describe which empty fields are omitted. Escape LaTeX-special text characters, for example `\&`, `\%`, `\_`, `\#` and `\$`. Use `\nolinkurl{...}` for long visible URLs, and `\href{URL}{label}` for custom links.

The default document class is `\documentclass[a4paper,10pt]{extarticle}`. Change `a4paper` to `letterpaper` for US Letter. The class font size is a fallback; automatic mode overrides the sizes used by the standard template. Margins are 10 mm left/right/bottom and 8 mm at the top. To override them, use `\geometry{margin=12mm}` after loading the style. Increasing margins reduces the available space and triggers a new search. For multilingual Latin-script documents, change the Babel language and translate headings/content (and the `Technologies:` label in the style if needed). Arbitrary Unicode scripts are not supported by pdfLaTeX.

### Package options

```latex
\usepackage{resume-style}                        % Automatic layout (default)
% \usepackage[auto,ats,nobibliography]{resume-style}
```

| Option | Effect |
| --- | --- |
| `auto` | Adaptive typography and spacing. Default. |
| `compact` | Fixed compact spacing; uses the class font size. |
| `dense` | Fixed tighter leading and spacing. |
| `comfortable` | Fixed generous spacing. |
| `noicons` | Text-only contact header. |
| `nobibliography` | No BibLaTeX, Biber or publications section in the example. |
| `ats` | Text-only contacts, linear entry headings, typed signature without image. |

Choose **at most one** layout option (`auto`, `compact`, `dense`, `comfortable`). The other options are independent and combinable. Clean auxiliary files when switching bibliography support on or off; stale BibLaTeX commands otherwise may cause errors. In ATS mode the PDF is easier to extract in reading order, but no template guarantees compatibility with every applicant tracking system. Review the actual text (`pdftotext resume-LaTeX-template.pdf -`) before submitting.

## Adaptive layout

The automatic layout is a discrete search over real typesetting results. It does not resize a finished PDF, count words, truncate content, or put the entire document in a non-breakable box. It first tries the largest size with generous spacing, then a tighter layout at that same size. Only then does it reduce the font and repeat. This is important because a résumé may fit with a larger font and slightly smaller gaps, even when the generous version of that font overflows.

| Normal font | Description font | Generous / tight profile IDs | Small-text leading (generous / tight) |
| ---: | ---: | ---: | ---: |
| 12 pt | 11.5 pt | 13 / 12 | 14 / 12.8 pt |
| 11.5 pt | 11 pt | 11 / 10 | 13.2 / 12.2 pt |
| 11 pt | 10.5 pt | 9 / 8 | 12.6 / 11.5 pt |
| 10.5 pt | 10 pt | 7 / 6 | 11.8 / 10.9 pt |
| 10 pt | 9.5 pt | 5 / 4 | 11.2 / 10.3 pt |
| 9.5 pt | 9 pt | 3 / 2 | 10.6 / 9.8 pt |
| 9 pt | 8.5 pt | 1 / 0 | 9.8 / 9 pt |

Heading/name sizes, table row heights, section gaps, paragraph gaps, entry and bullet spacing, skill and publication spacing and the space above the signature change with the selected profile. The values are centralized in `\resumeAutoApply` and `\resumeAutoTypography` in `resume-style.sty`; they are not repeated in the document body. The algorithm prefers font size first, then the more generous spacing at that size. This is the largest *available profile*, not a mathematical optimum over every possible font and spacing combination.

### How the search converges

1. On the first pass, start at profile 13. Typeset the actual document normally.
2. Count the shipped PDF pages after the last page has been emitted. If more than one page is needed, select the next lower profile.
3. Write the next candidate and a dependency fingerprint to the `.aux` file. `latexmk` sees the changed auxiliary file and repeats compilation.
4. Stop when the current profile fits or profile 0 is reached. Biber processing and changes to the compiled bibliography may restart the search. `.latexmkrc` permits up to 30 repeats for this process.
5. Reuse the stable candidate on subsequent builds. The `.aux` is a cache, not a file to edit or publish.

The source file, style, default bibliography, compiled bibliography, paper/text dimensions, ordinary TeX inputs and signature images are tracked. Files used through `\input` are discovered during compilation and remembered for future runs, including inputs in subdirectories. If you add custom assets not tracked by these mechanisms, register their relative paths **in the preamble**:

```latex
\resumeTrackFile{data/other-publications.bib}
\resumeTrackFile{image/custom-logo.png}
```

Use ordinary filenames without commas or TeX-special characters. For changes in untracked settings (e.g. updated system fonts or custom dynamic content), clean the build and rerun. A short résumé may still leave some white space: the 12 pt ceiling prevents excessively large type or artificial gaps. Conversely, 8.5 pt description text is a last-resort size; prioritize readability and shorten the résumé if it becomes too dense. If the minimum profile cannot fit, the full document remains on multiple pages and the log reports a warning. Extremely long unbreakable strings or unusually large custom graphics may still need manual adjustment.

### Fixed layouts and manual control

Manual spacing overrides are intended for fixed profiles; the adaptive engine intentionally replaces these values. Place custom settings after loading `resume-style`, before `\begin{document}`:

```latex
\usepackage[compact]{resume-style}
\setlength{\resumeSectionBefore}{5pt}  % Before headings
\setlength{\resumeSectionAfter}{2pt}   % After headings
\setlength{\resumeEntrySep}{2pt}       % Between entries
\setlength{\resumeBulletSep}{0pt}      % Between bullets
\setlength{\resumeBulletTopSep}{0pt}   % Around bullet lists
\setlength{\resumeSkillSep}{1pt}       % Between skill blocks
\setlength{\resumeHeaderSep}{1pt}      % Between header lines
\setlength{\resumePublicationSep}{0pt} % Between publications
\setlength{\resumeSignatureSep}{3pt}   % Above signature
\setlength{\resumeParagraphSep}{0pt}   % Ordinary paragraph gap
\renewcommand{\resumeLineSpread}{0.97} % Line spacing multiplier
\renewcommand{\resumeTableStretch}{0.94} % Table row multiplier
```

Margins, the `\resumeRightColumnFraction` (default `0.30`) and signature dimensions can be changed in either fixed or adaptive mode. Prefer the automatic mode unless a precise house style is required.

## Command reference

| Command | Arguments / purpose |
| --- | --- |
| `\resumeHeader` | Name, location, contact commands |
| `\resumeContact[icon]` | Link target, visible label; optional icon |
| `\resumeContactSeparator` | Space and allowed line break between contacts |
| `\resumeProfile` | Introductory text |
| `\resumeSubHeadingListStart` / `End` | Outer list for entry commands |
| `\resumeSubheading` | Title, dates, organization, location |
| `\resumeSubheadingEdu` | Title, dates, institution, location, additional details |
| `\resumeItemListStart` / `End` | Inner list of descriptive bullets |
| `\resumeItem` | Bullet text |
| `\resumeProject` | Name, dates, metadata, link/label, description, technologies |
| `\resumeSkill` | Category, content on a separate indented line |
| `\resumeSkillInline` | Category, content on the same line |
| `\resumePublications` | `*` for all records, or comma-separated citation keys |
| `\resumePublication` | One manual full citation, inside an existing list |
| `\resumeSignature[image]` | Place/date, typed name, optional image |
| `\resumeTrackFile` | Additional dependency for adaptive cache invalidation |

### Header and experience

```latex
\resumeHeader{Full Name}{City, Country}{%
  \resumeContact[envelope]{mailto:email@example.com}{\nolinkurl{email@example.com}}%
  \resumeContactSeparator
  \resumeContact[github]{https://github.com/username}{GitHub}%
}

\section{Professional Experience}
\resumeSubHeadingListStart
  \resumeSubheading{Data Analyst}{2024--Present}{Example Company}{City}
  \resumeItemListStart
    \resumeItem{Automated recurring reports and documented the analysis.}
    \resumeItem{Designed reproducible workflows for business stakeholders.}
  \resumeItemListEnd
\resumeSubHeadingListEnd
```

The header sets PDF metadata. Use an empty icon or the `noicons` option for plain text. The entry command creates an item itself: do not add another `\item`. Remove the inner list if descriptions are unnecessary; do not leave an empty list. Use the same structure for education and projects. Long left/right fields wrap within their respective columns; ATS mode prints them linearly instead.

### Projects and skills

```latex
\section{Projects}
\resumeSubHeadingListStart
  \resumeProject{example-project}{2026}{Public / MIT License}
    {\href{https://example.com/project}{Repository}}
    {A reproducible example project.}{Python, R}
\resumeSubHeadingListEnd

\section{Skills}
\resumeSkillInline{Programming}{Python, SQL, R}
\resumeSkill{Tools}{Git, Docker, LaTeX}
```

The final education argument and the description/technologies arguments of a project may be empty. Legacy commands `\resumeSubSubheading`, `\resumeProjectHeading`, `\resumeSubItem` and `\classesList` are retained for earlier users.

### Publications

Replace the fictional records in `references.bib` with your own records and valid DOI/URL data. With bibliography enabled, the style loads BibLaTeX with `backend=biber`, `style=apa` and `sorting=ydnt` (year descending, then name/title).

```latex
\section{Publications}
\resumePublications{*}
% Or: \resumePublications{author2026sample,author2025chapter}
```

The automatic command uses a separate reference section so other citations do not contaminate the selected list. For a hand-picked order, use `\resumePublication{key}` inside an `itemize` or the standard bullet list. If there are no publications, remove the section or enable `nobibliography` (and clean stale auxiliary files). An empty database or invalid key may generate an empty bibliography or a warning.

### Signature

A typed signature is optional; remove the command entirely to omit it. To overlay a handwritten image on the typed name:

```latex
\resumeSignature[image/handwritten_signature.png]
  {City, Country, DD/MM/YYYY}{Full Name}
```

The signature is intentionally superimposed, anchored at the right edge of the typed name. The image reserves its actual vertical extent without adding a separate text line. Its width is capped at the signature cell width. A missing image falls back to the typed name with a warning; ATS mode omits the image deliberately.

```latex
% In the preamble (all layout modes):
\setlength{\resumeSignatureWidth}{4cm}
\setlength{\resumeSignatureHeight}{1.5cm}
\renewcommand{\resumeSignatureOffset}{-0.40\height}
% Optional crop: left, bottom, right, top (graphicx trim values)
% \renewcommand{\resumeSignatureTrim}{0 0 0 0}
```

Use a transparent PNG for good results; a more negative offset lowers the image relative to the name. The included image is a generic "Full Name" example. Do not publish your personal signature or private contact details in a public template repository.

## Troubleshooting

| Symptom | Action |
| --- | --- |
| First compilation produces two pages | Use latexmk or rerun pdfLaTeX until `Adaptive layout changed` disappears. |
| Font remains small after removing content | Clean auxiliary files and rebuild. Check additional sources are tracked. |
| Final PDF still has multiple pages | Check the minimum-profile warning. Shorten descriptions, remove redundant sections or keep a readable multi-page CV. |
| `File '...sty' not found` | Install the named package through your TeX distribution; ensure the editor and terminal use that distribution. |
| Undefined citations or empty publications | Verify keys/database, run Biber and rerun latexmk. |
| BibLaTeX errors after toggling `nobibliography` | Clean old auxiliary files and rebuild. |
| `latexmk` is not found | Install latexmk (and Perl if needed) or use manual pdfLaTeX/Biber passes. |
| Wrong compiler | Use pdfLaTeX, not XeLaTeX or LuaLaTeX. |
| `Overfull \\hbox` | Shorten an unbreakable field/URL or adjust the entry column fraction. |
| Preview on GitHub is stale | Download the build artifact and update `resume.pdf`, or verify the publish job and branch permissions. |

## Testing and maintenance

The optional regression suite uses Python 3 (standard library only), latexmk, pdfLaTeX, Biber and Poppler (`pdfinfo`, `pdftotext`). It creates isolated temporary copies of the template, so generated fixtures and build files never enter the source tree.

```sh
python tests/smoke.py --jobs 3
# Keep compiled fixtures for visual inspection:
python tests/smoke.py --keep ./build/fixtures
```

The suite checks the default example, short/dense/overflow content, ATS, signature and missing-image handling, selected publications, fixed Letter layout, a separate output directory, long fields, and cache resizing when an external source changes. It verifies page counts, selected text, profile convergence, and overfull boxes. Visual inspection is still needed for any new customized layout.

## GitHub Actions

The workflow checks pull requests, relevant pushes to `main`, and manual dispatches. The read-only build job compiles with the TeX Live 2025 environment and uploads `compiled-resume`. A separate regression job tests synthetic examples. Only when both jobs succeed does the publish job update the tracked `resume.pdf` on `main`, provided the source revision is still current. Pull requests cannot trigger the write-enabled publish job. A stale build is skipped; a concurrent push cannot be overwritten by a forced update because no force push is used.

Repository settings or branch protection may prevent the preview commit. In that case download the artifact, update the preview manually or remove the publish job. The workflow references versioned third-party actions; periodically review their releases and update them deliberately. Do not enable unrestricted shell escape for untrusted documents. Local builds and YAML validation are tested; the remote workflow should be verified in the repository after pushing the release.

## Credits and license

Template adaptations and modular/adaptive layout: **Luigi Piccirillo**.

Based on [Jake's Resume](https://github.com/jakegut/resume) by Jake Gutierrez (MIT) and [sb2nov/resume](https://github.com/sb2nov/resume) by Sourabh Bajaj (MIT). The [anonymous Overleaf version](https://www.overleaf.com/latex/templates/jakes-resume-anonymous/cstpnrbkhndn) is listed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Changes include modular commands, adaptive typography, optional bibliography/signature, wrapping and linear layouts, tests and build automation. The original MIT license and upstream copyright notices are retained in [LICENSE](./LICENSE); retain applicable attribution and license notices when redistributing. Example data is fictional, not an actual résumé.
