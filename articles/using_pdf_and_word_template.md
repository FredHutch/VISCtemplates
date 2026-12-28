# Using a VISC Report Template

## Getting started with a template

There are a few different types of reports available:

- **empty**: A blank report template that includes the VISC header, but
  no other text.
- **generic**: A PT report template that includes generic text that can
  be adapted to your statistical analysis.
- **bama**: A PT report template for the BAMA assay.
- **nab**: A PT report template for the NAb assay.
- **adcc**: A PT report template for the ADCC assay.

To use a VISC report template, run this in your VISC analysis project:

``` r

library(VISCtemplates)
use_visc_report(
  report_name = "VDCnnn_BAMA_PTreport_interim_blinded", # the name of the report file
  path = "BAMA", # the path within the active directory, usually the name of the assay
  report_type = "bama" # "empty", "generic", "bama", "nab", or "adcc"
)
```

If you choose any `report_type` other than `"empty"`, this will set up a
specific structure in the directory specified in `path`. Continuing with
the BAMA example above, this structure looks like:

    |- BAMA/
    |  +- README.md                                     # created if BAMA/ is new
    |  +- VDCnnn_BAMA_PTreport_interim_blinded/              
    |     +- README.md                                  # report-level guide
    |     +- VDCnnn_BAMA_PTreport_interim_blinded.Rmd       # VISC report template
    |     +- child-docs/                                 # folder with "child" .Rmd documents
    |       +- biological-endpoints.Rmd
    |       +- lab-methods.Rmd
    |       +- statistical-methods.Rmd

The “child” R Markdown documents contain standardized language for the
methods sections of PT reports. Edit these as needed for the specifics
of your analysis. These report-specific methods are separate from shared
study content in `docs/`.

You can use a VISC report template through the RStudio GUI
(`File > New File > Rmarkdown... > From Template`), or with
[`rmarkdown::draft()`](https://pkgs.rstudio.com/rmarkdown/reference/draft.html),
but this does not automatically generate the “child” R Markdown
documents, so you will have to do that manually or with
[`use_visc_methods()`](https://fredhutch.github.io/VISCtemplates/reference/use_visc_methods.md)
if you choose this option. Specify the assay explicitly, for example
`use_visc_methods(path = "BAMA/VDCnnn_BAMA_PTreport_interim_blinded", assay = "bama")`.

## Knit to PDF or Word

The VISC report R Markdown template knits to either a PDF or Word
document.

- Use the Knit button to select either the PDF (visc_pdf_document) or
  Word (visc_word_document) output.
- Note the shortcut Ctrl-Shift-K will run the first output in the YAML,
  will be the last output run (starts off as PDF first).
- If you want to run both reports in one command, use
  [`rmarkdown::render()`](https://pkgs.rstudio.com/rmarkdown/reference/render.html)
  with `output_format = 'all'`.

See the package README for Pandoc and LaTeX requirements. The report
also uses these packages, which can be installed if needed:

``` r

install.packages(c("conflicted", "ggplot2", "dplyr", "knitr", "kableExtra", "flextable"))
```

## Using the template

There are some new functions and coding conventions that help with
knitting the report to both outputs.

### Page breaks

- For page breaks use
  [`insert_break()`](https://fredhutch.github.io/VISCtemplates/reference/insert_break.md)
  function.

### Referencing

**Figure and table references**

- For figure and table references use
  [`insert_ref()`](https://fredhutch.github.io/VISCtemplates/reference/insert_ref.md)
  function.
  - For example: `` `r insert_ref('fig:response-rate-plot')` ``.
- Use chunk names with letters, digits, and dashes (no spaces or
  underscores).
- Do not use figure or table labels in chunk headings or kable code
  (e.g., don’t use
  `fig.cap = "My Figure Caption \\label{my_figure_label}"`). Rmarkdown
  will automatically assign the chunk name as the figure/table reference
  label.

**Sections**

- For referencing sections, use
  [`insert_ref()`](https://fredhutch.github.io/VISCtemplates/reference/insert_ref.md)
  but you must list both the section label and the desired section name
  - For example: `` `r insert_ref('referencing', 'Referencing')` ``
    gives [Referencing](#referencing).
  - For example: `` `r insert_ref('page-breaks', 'Page breaks')` ``
    gives [Page breaks](#page-breaks).
- For PDF output the matching section number is displayed regardless of
  the section name listed.
- For Word output the section name listed is displayed.

**References/Bibliography**

- For referencing papers inline, simply use the @ symbol before bib file
  reference (e.g., “As specified in `@Huang:2013fl`, …”).
- For referencing papers in parentheses at the end of a sentence, use
  brackets and the @ symbol (e.g., `[@Huang:2013fl]`). The parentheses
  will be automatically included - do not add any extra.
- For multiple papers in the same citation, separate with a semicolon
  (e.g., `[@Suissa1985; @Lyderson2009]`).

### Tables

- Only output one table per code chunk.
- Make sure to have `format = output_type` in the
  [`knitr::kable()`](https://rdrr.io/pkg/knitr/man/kable.html) call
  - `output_type` is either “latex” or “pandoc” depending on current
    report output.
- The table name will be chunk name plus “tab:”.
  - For example, if chunk name is “descriptive-stats” then the table
    label will be “tab:descriptive-stats”
- Note that Word output cannot support many kableExtra features, such as
  [`kableExtra::kable_styling()`](https://rdrr.io/pkg/kableExtra/man/kable_styling.html).
  - Set `warning=kable_warnings` chunk option, otherwise Word output
    will have unwanted warnings.

### Figures

- Only output one figure per code chunk.
- Figure name will be chunk name plus “fig:”.
  - i.e. if chunk name is “my-boxplot” then the figure label will be
    “fig:my-boxplot”.

### P values

- When using
  [`VISCfunctions::pretty_pvalues()`](https://fredhutch.github.io/VISCfunctions/reference/pretty_pvalues.html)
  make sure to use `output_type = output_type`, `bold = pandoc_markup`,
  and `italic = pandoc_markup`. This will give the appropriate markup
  depending on PDF or Word output.

### Sourcing external R scripts

- When using the [`source()`](https://rdrr.io/r/base/source.html)
  function for external R scripts, use its `local = TRUE` argument. This
  will ensure that the objects created are placed in your Rmd’s
  environment, rather than your global environment, which is a safer
  practice.

### Loading external data

- When using the [`data()`](https://rdrr.io/r/utils/data.html) function
  to load external data (e.g. from another package), specify
  `envir = environment()`. This will ensure that the object is placed in
  your Rmd’s environment, rather than your global environment, which is
  a safer practice. See the “Good practice” section in
  [`?utils::data`](https://rdrr.io/r/utils/data.html) for more info.
- For loading VISC datapackages and checking data hashes, see
  [`?visc_load_pdata`](https://fredhutch.github.io/VISCtemplates/reference/visc_load_pdata.md).
