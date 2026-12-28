# Load a VISC pdata object and check data hash

Allows for loading a pdata object either from active project repo (e.g.,
during review) or from the library installed location. This facilitates
task switching when transitioning from ad hoc review to production
reporting.

## Usage

``` r
visc_load_pdata(
  .data,
  proj_or_datapackage = c("datapackage", "proj", "repo"),
  criteria = NULL,
  package = NULL,
  lib.loc = NULL
)
```

## Arguments

- .data:

  pdata as name or character, e.g., PKGNAME_ASSAY or "PKGNAME_ASSAY"

- proj_or_datapackage:

  whether to load the data from an installed datapackage (`datapackage`,
  the default) or the current project repo (`proj` or `repo`)

- criteria:

  NULL (default) or a character string containing exactly 32 lowercase
  hexadecimal characters. This is the expected hash of the loaded R
  object, computed with
  [`digest::digest()`](https://eddelbuettel.github.io/digest/man/digest.html).
  Not a package version or file hash.

- package:

  only used in `datapackage` mode. NULL (default; standard VISC pdata
  naming) or character. If NULL, look for pdata named `.data` in package
  \<portion of `.data` before the first underscore\>. If not NULL, look
  for pdata named `.data` in package `package`.

- lib.loc:

  library path from which to load the data package when in `datapackage`
  mode. Passed internally to
  [`utils::data()`](https://rdrr.io/r/utils/data.html). NULL searches
  the default library search location, typically the first element of
  [`.libPaths()`](https://rdrr.io/r/base/libPaths.html).

## Value

pdata object

## Details

A valid supplied hash is checked in both installed-datapackage and
project/repository modes. If `criteria` is NULL, a warning is issued and
the data are returned without checking. A malformed hash also causes a
warning and skips checking; it does not stop loading. A valid hash that
does not match the loaded object causes an error. A successful match
returns the object.

## Examples

``` r
if (FALSE) { # \dontrun{
# default behavior: loads a pdata from the currently installed package, no criteria checking
visc_load_pdata(Hassell750_ics)

## add a check against hash
visc_load_pdata(Hassell750_ics, criteria = "4f054442a6549bffcd947af4b0da9155")

# load a pdata from the active project repo, not installed
visc_load_pdata(Hassell750_ics, proj_or_datapackage = "proj")

## add check against hash
visc_load_pdata(Hassell750_ics, proj_or_datapackage = "proj",
  criteria = "09ab8a5a3831e854d21144d89557ccb1")
## skips criteria check if looking at datapackage
} # }
```
