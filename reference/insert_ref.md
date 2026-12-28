# Cross-reference a figure, table, or section

Cross-reference a figure, table, or section

## Usage

``` r
insert_ref(ref, section_name = NA)
```

## Arguments

- ref:

  character string with the reference type and chunk label

- section_name:

  character string with the section name to display for Word output
  (default is NA)

## Value

inserts a link to a table, figure, or section in a PDF or Word report

## Details

`section_name` only used for Word output (pandoc). For Word output, if
`section_name` is not NA a section reference is created, otherwise a
figure or table reference is created.

## Examples

``` r

if (FALSE) insert_ref("tab:my-results") # \dontrun{}
if (FALSE) insert_ref("fig:box-plots") # \dontrun{}
if (FALSE) insert_ref("stats-methods") # \dontrun{}
if (FALSE) insert_ref("stats-methods", "Stats Methods") # \dontrun{}
```
