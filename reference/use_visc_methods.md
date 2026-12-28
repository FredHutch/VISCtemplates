# Use template files for methods sections in PT reports

Creates a "child-docs" directory that contains 3 "child" R Markdown
documents used in PT reports: statistical-methods.Rmd, lab-methods.Rmd,
and biological-endpoints.Rmd. These report-specific files are separate
from shared study content in the project's docs/ directory.

## Usage

``` r
use_visc_methods(
  path = ".",
  assay = c("generic", "bama", "nab", "adcc"),
  interactive = TRUE
)
```

## Arguments

- path:

  path within the active project

- assay:

  "generic", "bama", "nab" or "adcc"

- interactive:

  TRUE by default. FALSE is for non-interactive unit testing only.

## Examples

``` r
if (FALSE) { # \dontrun{
use_visc_methods(path = "bama/BAMA-PT-Report", assay = "bama")
} # }
```
