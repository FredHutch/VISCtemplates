# knitr figure wrapper for ggplot2-type objects

Inserts a figure as a knitr sub-chunk so that chunk options (such as
captions) can be set programmatically and looped runtime rather than
being hard-coded per figure. This is useful when figures are generated
inside a loop or function and you still want per-figure captions and
cross-referencing. When run interactively, the figure(s) are simply
printed. This intended for ggplot, patchwork, cowplot, grid/grob,
gtable, or lattice-type plots. For use of base R plots use this
deprecated version: insert_fig_subchunk_deparse

## Usage

``` r
insert_fig_subchunk(
  fig,
  fig_chunk_name,
  fig_caption_short,
  fig_caption_long,
  .interactive = interactive()
)
```

## Arguments

- fig:

  A plot object (e.g. a ggplot or any object with a print method) to be
  rendered in the sub-chunk. For base R plots, see
  ?insert_fig_subchunk_deparse

- fig_chunk_name:

  A character string giving the knitr chunk label for the generated
  sub-chunk (e.g., "fig-cd4-env-infg"). Must be unique within the
  document. Use letters, digits, hyphens, or periods. Spaces, commas,
  underscores, and quotes are rejected.

- fig_caption_short:

  A character string used as the short figure caption (passed to the
  `fig.scap` chunk option).

- fig_caption_long:

  A character string used as the full figure caption (passed to the
  `fig.cap` chunk option).

- .interactive:

  Logical; whether to treat the call as interactive. When `TRUE`, the
  figure is printed directly (useful when developing or running code
  interactively); when `FALSE`, the figure is emitted as a knitr
  sub-chunk. Defaults to
  [`base::interactive()`](https://rdrr.io/r/base/interactive.html), so
  it normally reflects the current session. Recommended to leave at
  default.

## Value

When run non-interactively it writes the knitted sub-chunk output via
[`cat()`](https://rdrr.io/r/base/cat.html); When run interactively it
prints `fig` directly, and invisibly returns `NULL`.

## Examples

``` r
if (FALSE) { # \dontrun{
library(ggplot2)
p <- ggplot(mtcars, aes(wt, mpg)) + geom_point()
insert_fig_subchunk(
  fig               = p,
  fig_chunk_name    = "mtcars-scatter",
  fig_caption_short = "Weight vs. MPG",
  fig_caption_long  = "Scatterplot of car weight against fuel efficiency (mpg)."
)
} # }
```
