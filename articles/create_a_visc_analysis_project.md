# How to use a VISC analysis project template

## Step one: Create project locally

Use
[`create_visc_project()`](https://fredhutch.github.io/VISCtemplates/reference/create_visc_project.md)
to specify where to save your analysis project. The function will set up
an R project for your analysis that follows VISC’s standard directory
structure.

``` r

library(VISCtemplates)

create_visc_project("H:/visc-projects/VDC###Analysis")
```

The directory name should match the CAVD name with “Analysis” at the
end: `VDC###Analysis`. For example: `Gallo477Analysis`. Some studies
have other names for the trial protocol, but be sure to use the CAVD
name.

The
[`create_visc_project()`](https://fredhutch.github.io/VISCtemplates/reference/create_visc_project.md)
function will produce the following structure and templates:

    [VDCnnn]Analysis
    |- .github/
    |  +- pull_request_template.md   # template for GitHub PRs
    |
    |- .gitignore                     # File types that VISC ignores
    |
    |- docs/
    |  +- background.Rmd              # Background section of PT report
    |  +- objectives.Rmd              # Objectives section of PT report
    |  +- bibliography.bib            # Project-level bibliography
    |  +- presentations/              # Protocol presentations
    |
    |- inst/WORDLIST                  # A list of words that will be ignored during spell check
    |
    |- R/                             # R functions
    |  +- colors-and-shapes.R          # Used to assign group colors and shapes across projects
    |  +- study_schema.R              # Used to generate table with study design
    |
    |- README.md                      # top-level description of content and guide to users
    |
    |- VDCnnnAnalysis.Rproj            # R project file

By default, this is an analysis project, not an R package. Set
`package = TRUE` to also initialize package-specific files such as
`DESCRIPTION` and `NAMESPACE`. The temporary `README.Rmd` is removed
after rendering; edit `README.md` directly.

### Step Two: GitHub

Once you’ve created the project locally, initialize Git and push to
github.com/FredHutch:

``` r

# Make your project a git repo
usethis::use_git()

# Create a remote repo GitHub, push your work, and open the webpage
usethis::use_github(organisation = "FredHutch", private = TRUE, protocol = "ssh")
# Make sure your repo is private.
```

Note that you must have an [SSH key](https://happygitwithr.com/ssh-keys)
set up to do this.

You still need to set the permissions to the project to vidd-visc:

- Settings → Manage access → Invite teams or people (button) → vidd-visc
  (shows up as FredHutch/vidd-visc)

Set up branch protections:

- In repository settings, protect the project’s default branch
  (typically `main`) and require pull request reviews before merging.

### Step Three: Documentation

Now you can begin editing the documentation.

1.  README.md: Open README template and add things like documentation of
    SST.
2.  docs/: Write the study background, objectives, and other text that
    is shared across reports.
3.  R/: Adapt the R function templates for the study schema and group
    colors.

### Step Four: Start Analysis Work

The above setup steps are done on the project’s default branch
(typically `main`). When you’re ready to begin work on the analysis,
create a branch for the report. For example, if you are working on a
BAMA report, run this in a terminal:

``` sh
git checkout -b bama-analysis
```

Now initialize your report using the templates available in this
package:

``` r

library(VISCtemplates)
use_visc_report(
  report_name = "BAMA-PT-Report", # the name of the report file
  path = "BAMA", # the path within the active directory, usually the name of the assay
  report_type = "bama"
)
```

Refer to documentation for `use_visc_report` for the full list of
available options for `report_type`, including `"generic"` for
general-purpose use, `"empty"` for a bare-bones skeleton, and additional
assay-specific templates for `"nab"` and `"adcc"`.

See the “Using a VISC Report Template” vignette for more details on how
to use a report template.

``` r

vignette("using_pdf_and_word_template")
```

## Spell Check

When the template is generated, it creates a list of custom words that
are frequently ignored in VISC reports. This is saved in
`inst/WORDLIST`. You can check spelling of files and update `WORDLIST`
using the [`spelling` package](https://docs.ropensci.org/spelling/). The
`spelling` package only spell checks text blocks, not code chunks.

``` r

install.packages("spelling")

library(spelling)

spell_check_files("BAMA/BAMA-PT-Report/BAMA-PT-Report.Rmd")
```
