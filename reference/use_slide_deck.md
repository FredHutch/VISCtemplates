# Use a Slide Deck

Creates a template R Markdown file for a slide presentation (PPTX)

## Usage

``` r
use_slide_deck(
  deck_name = "VDCnnn_assay_slides",
  path = ".",
  interactive = TRUE
)
```

## Arguments

- deck_name:

  name of the file/folder (character, no extension, no subdirectory)

- path:

  folder within the active project where the deck should be created

- interactive:

  TRUE by default; FALSE for non-interactive unit testing only

## Examples

``` r
if (FALSE) { # \dontrun{
use_slide_deck(
  deck_name = "VDCnnn_Assay_Slides",
  path = "slides"
)
} # }
```
