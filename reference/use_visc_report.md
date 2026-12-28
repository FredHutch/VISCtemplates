# Use a VISC Report Template

This function creates a template R Markdown file for a VISC report.

## Usage

``` r
use_visc_report(
  report_name = "VDCnnn_assay_PTreport",
  path = ".",
  report_type = c("empty", "generic", "bama", "nab", "adcc"),
  interactive = TRUE
)
```

## Arguments

- report_name:

  name of the file (character)

- path:

  path of the file within the active project

- report_type:

  "empty", "generic", "bama", "nab", or "adcc"

- interactive:

  TRUE by default. FALSE is for non-interactive unit testing only.

## Examples

``` r
if (FALSE) { # \dontrun{
use_visc_report(
  report_name = "McElrath708_BAMA_PT_Report_blinded",
  path = "BAMA",
  report_type = "bama"
  )
} # }
```
