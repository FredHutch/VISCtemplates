# Custom PowerPoint output format for VISC slide decks

Wraps
[`rmarkdown::powerpoint_presentation()`](https://pkgs.rstudio.com/rmarkdown/reference/powerpoint_presentation.html),
defaulting `reference_doc` to one of the Fred Hutch branded PPTX
templates bundled with VISCtemplates.

## Usage

``` r
visc_pptx_document(style = c("Light", "Navy"), ...)
```

## Arguments

- style:

  Character, one of c("Light", "Navy"). Selects which Fred Hutch branded
  PPTX template to use as `reference_doc`.

- ...:

  Additional arguments passed to
  [`rmarkdown::powerpoint_presentation()`](https://pkgs.rstudio.com/rmarkdown/reference/powerpoint_presentation.html),
  e.g. `slide_level`.
