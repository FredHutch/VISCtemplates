# Set pandoc markup

Use this for conditionally formatting output when knitting both PDF
(Latex) and Word document reports.

## Usage

``` r
set_pandoc_markup(output_type)
```

## Arguments

- output_type:

  character string of document output type

## Value

logical

## Examples

``` r
set_pandoc_markup("latex")
#> [1] FALSE
set_pandoc_markup("pandoc")
#> [1] TRUE
pandoc_markup <- set_pandoc_markup(output_type = get_output_type())
```
