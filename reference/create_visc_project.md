# Create a VISC project

Creates a new R project with a VISC analysis project structure.

## Usage

``` r
create_visc_project(path, interactive = TRUE, package = FALSE)
```

## Arguments

- path:

  file path

- interactive:

  TRUE by default. FALSE is for non-interactive unit testing only.

- package:

  FALSE by default. Set TRUE to create project as an R package and you
  want package-specific files (DESCRIPTION, NAMESPACE) to be initiated.

## Value

opens a new RStudio session with template project directory
