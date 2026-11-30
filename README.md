# LaTeX Resume Template

A clean, single-column resume inspired by Jake's Resume, with automatic font sizing and spacing. Designed for professional, technical and academic applications, it fits your content on one page whenever possible.

[![Download Template](https://img.shields.io/badge/Download-Template-blue?style=for-the-badge&logo=github)](https://github.com/LPiccirillo/jakes-resume-inspired-latex-template/archive/refs/heads/main.zip)
[![View PDF](https://img.shields.io/badge/View-PDF-red?style=for-the-badge&logo=adobeacrobatreader)](https://lpiccirillo.github.io/jakes-resume-inspired-latex-template/resume.pdf)
[![Update PDF](https://img.shields.io/badge/Update-PDF-green?style=for-the-badge&logo=githubactions&logoColor=white)](https://github.com/LPiccirillo/jakes-resume-inspired-latex-template/actions/workflows/latex.yml)

[![Build Status](https://github.com/LPiccirillo/jakes-resume-inspired-latex-template/actions/workflows/latex.yml/badge.svg)](https://github.com/LPiccirillo/jakes-resume-inspired-latex-template/actions/workflows/latex.yml)

<a href="https://lpiccirillo.github.io/jakes-resume-inspired-latex-template/resume.pdf">
  <img src="https://lpiccirillo.github.io/jakes-resume-inspired-latex-template/preview.png?v=2" alt="Example resume — click to open the PDF" width="540">
</a>

*The preview and PDF are automatically updated after each successful build. Repository maintainers can also rebuild them manually by clicking **Update PDF** and selecting **Run workflow**.*

## Get started

### Online with Overleaf

1. Download the ZIP using the link above.
2. In [Overleaf](https://www.overleaf.com/), choose **New Project → Upload Project** and upload the ZIP.
3. Set `resume-LaTeX-template.tex` as the main document if needed, and select **pdfLaTeX** with a recent TeX Live version.
4. Replace the example content, recompile and download your PDF.

### On your computer

1. Download and extract the ZIP. Install a recent LaTeX distribution ([TeX Live](https://tug.org/texlive/), [TinyTeX](https://yihui.org/tinytex/) or [MiKTeX](https://miktex.org/)) if needed.
2. Open `resume-LaTeX-template.tex` in your LaTeX editor. Keep the files together.
3. Select **Latexmk (pdfLaTeX)** as the build command. Alternatively, run this in the extracted folder:

   ```sh
   latexmk -pdf resume-LaTeX-template.tex
   ```

Your compiled resume is `resume-LaTeX-template.pdf`. Latexmk runs LaTeX and Biber as needed; a single pdfLaTeX pass may not finish the automatic layout. On Windows, Latexmk may require Perl.

### Required LaTeX packages

Overleaf and a full TeX Live installation normally include everything you need. If you use a minimal installation such as TinyTeX, install any missing packages before compiling.

| Needed for | TeX Live / TinyTeX package names |
| --- | --- |
| Core layout, fonts and English text | `extsizes`, `iftex`, `lm`, `babel`, `babel-english`, `geometry`, `titlesec`, `enumitem`, `tools`, `graphics`, `hyperref` |
| Automatic compilation | `latexmk` |
| Contact icons (optional) | `fontawesome5` |
| APA publications (optional) | `csquotes`, `biblatex`, `biblatex-apa`, `biber` |

A recent pdfLaTeX installation already provides the LaTeX core (including `fontenc`) and `glyphtounicode.tex`. Package managers install the remaining dependencies automatically. The `lm`, `tools` and `graphics` packages provide `lmodern`, `tabularx` and `graphicx`, respectively.

**TinyTeX / RStudio:** run the following in the R console to install everything used by the full example (skip the optional lines if you do not use those features):

```r
# Only needed if the R package is not already installed:
# install.packages("tinytex")
tinytex::tlmgr_install(c("extsizes", "iftex", "lm", "babel", "babel-english",
                        "geometry", "titlesec", "enumitem", "tools",
                        "graphics", "hyperref", "latexmk"))
tinytex::tlmgr_install("fontawesome5") # Contact icons
tinytex::tlmgr_install(c("csquotes", "biblatex", "biblatex-apa", "biber")) # Publications
```

**TeX Live:** install missing packages with `tlmgr install` followed by the corresponding package names above. **MiKTeX:** enable automatic installation of missing packages in MiKTeX Console; its package names may differ. Use Latexmk with pdfLaTeX to compile, and make sure Biber is available if publications are enabled. On Windows, Latexmk may also require Perl.

## Make it yours

Edit **`resume-LaTeX-template.tex`**. The example includes a profile, professional experience, education, projects, skills, publications and a signature. Keep the sections you need; you may rename, reorder or remove any of them.

### Personal details

Fill in the six fields: name, location, international phone number (no spaces), email, LinkedIn username and GitHub username.

```latex
\resumePersonalInfo
{Your Name}
{City, Country}
{+10000000000}
{you@example.com}
{linkedin-username}
{github-username}
```

Leave unused fields as `{}`. Links and separators are handled automatically.

### Experience and education

Copy an existing entry, replace its text and add or remove bullet points. Keep entries inside `\resumeSubHeadingListStart` and `\resumeSubHeadingListEnd`.

```latex
\resumeSubheading{Job Title}{2024 -- Present}{Company}{City, Country}
\resumeItemListStart
\resumeItem{Describe your responsibilities and achievements.}
\resumeItemListEnd
```

Education uses the same structure, with an extra field for grades or honours:

```latex
\resumeSubheadingEdu{Degree}{2021 -- 2024}{University}{City}{GPA: 4.0/4.0}
```

### Projects and skills

Each project has six fields: name, year, visibility/license, repository, description and technologies. Copy an existing project and edit its fields. Use `\href{URL}{Label}` for a clickable repository link, or `{}` for an unused field.

For skills, use `\resumeSkill{Technical Skills}{...}` for a separate category line or `\resumeSkillInline{Languages}{English, Italian}` for an inline category.

### Optional features

- **Publications:** replace the fictional records in `references.bib`. `\resumePublications{*}` displays all records, newest first, in APA style. Use comma-separated citation keys instead of `*` to select specific entries. To disable publications entirely, change the style line to `\usepackage[nobibliography]{resume-style}`.
- **Signature:** the sample handwritten signature intentionally overlaps the typed name. Replace `image/handwritten_signature.png` with your own image, remove the optional image argument for a typed signature, or delete the entire `\resumeSignature` command. Never share a private signature unless intended.
- **ATS-oriented layout:** use `\usepackage[ats]{resume-style}` to remove contact icons, use linear headings and omit the handwritten image. No template guarantees compatibility with every ATS.
- **No icons:** use `\usepackage[noicons]{resume-style}` to retain the classic layout without contact icons.
- **US Letter:** change `a4paper` to `letterpaper` in the first document setting. Options can be combined, for example `[ats,nobibliography]`.

## Automatic layout

The template chooses the largest supported font size that fits, trying tighter spacing before reducing the font. It adjusts again when you add or remove content. No manual spacing commands are needed.

A longer build after editing is normal. If the resume is still too long at the smallest supported size, it continues on another page rather than hiding content. A very short resume may naturally leave some whitespace. You can keep the automatic setting or choose a fixed `compact`, `dense` or `comfortable` layout if you prefer.

## Which files do I edit?

| File | Purpose |
| --- | --- |
| `resume-LaTeX-template.tex` | Your resume — edit this file. |
| `references.bib` | Your publications, if needed. |
| `image/handwritten_signature.png` | Optional signature image. |

Keep `resume-style.sty` and `.latexmkrc` with your template; they handle the formatting and compilation. No Python or programming is required.

## Common questions

- **My resume is still two pages.** Compile using Latexmk, or recompile on Overleaf until the layout is stable. If it still needs two pages, shorten less relevant descriptions.
- **A LaTeX package is missing.** Install the named package using your distribution's package manager. With TinyTeX, for example, run `tinytex::tlmgr_install("package-name")` in RStudio (replace the name).
- **I changed bibliography settings or the layout seems stuck.** Clean auxiliary files in your editor (or use `latexmk -C resume-LaTeX-template.tex`) and rebuild. In Overleaf, use Recompile from scratch.
- **Special characters cause an error.** In ordinary text, escape characters such as `\&`, `\%`, `\_`, `\#` and `\$`.

## Credits and license

Created by Luigi Piccirillo. Inspired by [Jake's Resume](https://github.com/jakegut/resume) by Jake Gutierrez and [sb2nov/resume](https://github.com/sb2nov/resume) by Sourabh Bajaj (MIT). The [anonymous Overleaf version](https://www.overleaf.com/latex/templates/jakes-resume-anonymous/cstpnrbkhndn) is listed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See [LICENSE](./LICENSE) for the copyright notices and MIT terms; upstream works retain their own licenses. All example content is fictional.
