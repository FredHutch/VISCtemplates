# Insert a figure sub-chunk (deparse version)

**\[deprecated\]**

## Usage

``` r
insert_fig_subchunk_deparse(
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

## Details

A historical implementation of
[`insert_fig_subchunk()`](https://fredhutch.github.io/VISCtemplates/reference/insert_fig_subchunk.md)
that captures the figure by deparsing an expression rather than
assigning a printable object. It is less robust (fragile under code
instrumentation) but supports a wider range of figure types, including
base R plots. Prefer
[`insert_fig_subchunk()`](https://fredhutch.github.io/VISCtemplates/reference/insert_fig_subchunk.md)
for ggplot and other printable graphic objects; use this only when you
must defer evaluation of a base R plotting call.

## See also

[`insert_fig_subchunk()`](https://fredhutch.github.io/VISCtemplates/reference/insert_fig_subchunk.md)

## Examples

``` r
if (FALSE) { # \dontrun{
insert_fig_subchunk_deparse(
  fig               = plot(mtcars$wt, mtcars$mpg),
  fig_chunk_name    = "mtcars-scatter-base",
  fig_caption_short = "Weight vs. MPG",
  fig_caption_long  = "Scatterplot of car weight against fuel efficiency (mpg)."
)
} # }
```
