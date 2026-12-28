# Convert to a VISC Report Word document

Runs the VISC Report for Word output based on the
word-styles-reference.docx file.

## Usage

``` r
visc_word_document(toc = TRUE, fig_caption = TRUE, keep_md = TRUE, ...)
```

## Arguments

- toc:

  include table of contents

- fig_caption:

  all figure captions

- keep_md:

  keep the .md file

- ...:

  other options to pass to
  [`bookdown::word_document2()`](https://pkgs.rstudio.com/bookdown/reference/html_document2.html)

## Details

Normally used through `output:VISCtemplates::visc_word_document` in the
.rmd YAML
