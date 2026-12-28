# Convert to a VISC Report PDF/LaTeX document

Runs the VISC Report for PDF output based on the template.tex file.

## Usage

``` r
visc_pdf_document(latex_engine = "pdflatex", keep_tex = TRUE, ...)
```

## Arguments

- latex_engine:

  latex engine to use

- keep_tex:

  keep the .tex file

- ...:

  other options to pass to
  [`bookdown::pdf_document2()`](https://pkgs.rstudio.com/bookdown/reference/html_document2.html)

## Details

Normally used through `output:VISCtemplates::visc_pdf_document` in the
.rmd YAML
