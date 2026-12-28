# Changelog

## VISCtemplates 2.3.0

Improvements for users

- Add pkgdown website
  ([\#323](https://github.com/FredHutch/VISCtemplates/issues/323))
- Review and update misc. package documentation
  ([\#367](https://github.com/FredHutch/VISCtemplates/issues/367),
  [\#369](https://github.com/FredHutch/VISCtemplates/issues/369))
- Add Rmd-to-PPTX slide template with Fred Hutch branding
  ([\#363](https://github.com/FredHutch/VISCtemplates/issues/363))

Bugfixes

- Fix rendering issue with ADCC template due to new Median_Quartiles
  column in table
  ([\#364](https://github.com/FredHutch/VISCtemplates/issues/364))

Improvements for package contributors and maintainers

- Install XQuartz on macOS CI runner
  ([\#364](https://github.com/FredHutch/VISCtemplates/issues/364))
- Use Ubuntu 24.04 for R 4.1.0 and R 4.4.2 CI runners
  ([\#366](https://github.com/FredHutch/VISCtemplates/issues/366))

## VISCtemplates 2.2.0

Bugfixes

- Add missing comma in skeleton report to separate
  `install_git_workaround` arguments
  ([\#336](https://github.com/FredHutch/VISCtemplates/issues/336))

Documentation

- Update text around available report types in vignette on creating
  analysis project
  ([\#344](https://github.com/FredHutch/VISCtemplates/issues/344))

Improvements for users

- Improvements to longtables: caption width and notes in template about
  how to avoid page numbering and formatting issues
  ([\#345](https://github.com/FredHutch/VISCtemplates/issues/345))
- Added new
  [`insert_fig_subchunk()`](https://fredhutch.github.io/VISCtemplates/reference/insert_fig_subchunk.md)
  function to help facilitate looping of figure generation in reports
  ([\#343](https://github.com/FredHutch/VISCtemplates/issues/343))
- Add citations to bibliography.bib file referenced in reproducibility
  reports
  ([\#349](https://github.com/FredHutch/VISCtemplates/issues/349))
- Updates to pull request template
  ([\#231](https://github.com/FredHutch/VISCtemplates/issues/231))
- Drop unnecessary use of kable_warnings in skeleton.Rmd files to
  simplify report templates
  ([\#339](https://github.com/FredHutch/VISCtemplates/issues/339))

Improvements for package contributors and maintainers

- Update package authors and ORCIDs
  ([\#346](https://github.com/FredHutch/VISCtemplates/issues/346))

## VISCtemplates 2.1.0

Improvements for users

- New infrastructure to support installing and loading datapackages from
  a designated directory
  ([\#331](https://github.com/FredHutch/VISCtemplates/issues/331))
  - New function
    [`datapackage_path()`](https://fredhutch.github.io/VISCtemplates/reference/paths.md)
    to access `VISCTEMPLATES_DATAPACKAGE_PATH` environment variable
  - New argument `lib.loc` for
    [`visc_load_pdata()`](https://fredhutch.github.io/VISCtemplates/reference/visc_load_pdata.md)
- New function
  [`install_git_workaround()`](https://fredhutch.github.io/VISCtemplates/reference/install_git_workaround.md)
  to avoid
  [`remotes::install_git()`](https://remotes.r-lib.org/reference/install_git.html)
  error on network drive paths
  ([\#315](https://github.com/FredHutch/VISCtemplates/issues/315))
- Change name of `methods` folder within each report subfolder to
  `child-docs` to be more general-purpose
  ([\#309](https://github.com/FredHutch/VISCtemplates/issues/309))
- Remove
  [`check_pandoc_version()`](https://fredhutch.github.io/VISCtemplates/reference/check_pandoc_version.md)
  from report templates
  ([\#318](https://github.com/FredHutch/VISCtemplates/issues/318))
- Line breaks added between multiple contact personnel on title page of
  PDF report template
  ([\#308](https://github.com/FredHutch/VISCtemplates/issues/308))
- [`visc_load_pdata()`](https://fredhutch.github.io/VISCtemplates/reference/visc_load_pdata.md)
  gives more informative error message when serialized pdata file does
  not contain an R object of the same name
  ([\#303](https://github.com/FredHutch/VISCtemplates/issues/303))
- Default behavior of
  [`create_visc_project()`](https://fredhutch.github.io/VISCtemplates/reference/create_visc_project.md)
  no longer includes creation of package-specific files DESCRIPTION and
  NAMESPACE
  ([\#306](https://github.com/FredHutch/VISCtemplates/issues/306))
- Add option to drop SCHARP logo in PDF output
  ([\#312](https://github.com/FredHutch/VISCtemplates/issues/312))
- Add
  [`visc_load_pdata()`](https://fredhutch.github.io/VISCtemplates/reference/visc_load_pdata.md)
  examples to report template skeleton
  ([\#327](https://github.com/FredHutch/VISCtemplates/issues/327))
- Remove
  [`install_load_cran_packages()`](https://fredhutch.github.io/VISCtemplates/reference/install_load_cran_packages.md)
  from report template skeleton in favor of using
  [`library()`](https://rdrr.io/r/base/library.html) calls
  ([\#321](https://github.com/FredHutch/VISCtemplates/issues/321))
- Reproducibility table formatting changes to coordinate with recent
  VISCfunctions update that lengthens reproducibility packages table to
  include packages that are loaded but not attached
  ([\#329](https://github.com/FredHutch/VISCtemplates/issues/329),
  [\#332](https://github.com/FredHutch/VISCtemplates/issues/332))

Improvements for package contributors and maintainers

- Repair unit tests to work with `testthat 3.3.0`
  ([\#317](https://github.com/FredHutch/VISCtemplates/issues/317))
- Remove empty “examples” in template study schema to avoid minor issues
  ([\#319](https://github.com/FredHutch/VISCtemplates/issues/319))
- Run test knits in a `callr` session to isolate Rmd library calls from
  main R process
  ([\#320](https://github.com/FredHutch/VISCtemplates/issues/320))
- Drop dependency on `DataPackageR`
  ([\#324](https://github.com/FredHutch/VISCtemplates/issues/324))
- VISCtemplates now depends on R \>= 4.1.0
  ([\#334](https://github.com/FredHutch/VISCtemplates/issues/334))
- Use base pipe `|>` in package and templates
  ([\#310](https://github.com/FredHutch/VISCtemplates/issues/310))

## VISCtemplates 2.0.2

Improvements for users

- [`visc_load_pdata()`](https://fredhutch.github.io/VISCtemplates/reference/visc_load_pdata.md)
  no longer accepts a dataVersion (e.g. `0.1.2`) as its `criteria`
  argument. Use a 32-digit data hash, as has long been standard
  practice.
  ([\#297](https://github.com/FredHutch/VISCtemplates/issues/297))
- [`visc_load_pdata()`](https://fredhutch.github.io/VISCtemplates/reference/visc_load_pdata.md)
  gains a new optional `package` argument for loading pdata with a
  non-standard name.
  ([\#297](https://github.com/FredHutch/VISCtemplates/issues/297))

## VISCtemplates 2.0.1

Bug fixes

- [`visc_load_pdata()`](https://fredhutch.github.io/VISCtemplates/reference/visc_load_pdata.md)
  now works in `datapackage` mode for installed datapackages that use
  `LazyData: true` in their DESCRIPTION file
  ([\#293](https://github.com/FredHutch/VISCtemplates/issues/293))
- [`visc_load_pdata()`](https://fredhutch.github.io/VISCtemplates/reference/visc_load_pdata.md)
  now also works with standard evaluation, accepting a character string
  as its first argument
  ([\#295](https://github.com/FredHutch/VISCtemplates/issues/295))

Improvements for package contributors and maintainers

- Fix Codecov badge and URL
  ([\#287](https://github.com/FredHutch/VISCtemplates/issues/287))
- CI maintenance
  ([\#287](https://github.com/FredHutch/VISCtemplates/issues/287),
  [\#291](https://github.com/FredHutch/VISCtemplates/issues/291),
  [\#294](https://github.com/FredHutch/VISCtemplates/issues/294))

## VISCtemplates 2.0.0

Improvements for users

- Add new helper functions
  [`networks_path()`](https://fredhutch.github.io/VISCtemplates/reference/paths.md)
  and
  [`trials_path()`](https://fredhutch.github.io/VISCtemplates/reference/paths.md)
  ([\#271](https://github.com/FredHutch/VISCtemplates/issues/271))
- Added ADCC template
  ([\#109](https://github.com/FredHutch/VISCtemplates/issues/109))
- Improvements to Word document formatting
  ([\#212](https://github.com/FredHutch/VISCtemplates/issues/212),
  [\#281](https://github.com/FredHutch/VISCtemplates/issues/281))
- Better default colors and shapes for reports, in line with current
  report practices
  ([\#268](https://github.com/FredHutch/VISCtemplates/issues/268))
- Added to default gitignore: `.aux`, `.toc`, `.lof`, `.lot`, `.out`,
  `.smbdelete`, and cache files
  ([\#230](https://github.com/FredHutch/VISCtemplates/issues/230));
  `.html` files in `data-raw/`
  ([\#255](https://github.com/FredHutch/VISCtemplates/issues/255))
- Update PT report naming practice to
  `VDCnnn_assay_PTreport_interim/final_(un)blinded.Rmd`
  ([\#202](https://github.com/FredHutch/VISCtemplates/issues/202))
- Updated `README` practices
  - Structured `README.md` files are now created at the assay folder
    level at the time of calling
    [`use_visc_report()`](https://fredhutch.github.io/VISCtemplates/reference/use_visc_report.md),
    and minimally structured `README.md` files are created at the report
    folder level at the same time
    ([\#233](https://github.com/FredHutch/VISCtemplates/issues/233))
  - [`create_visc_project()`](https://fredhutch.github.io/VISCtemplates/reference/create_visc_project.md)
    now discards `README.Rmd` after knitting template to `README.md`
    ([\#223](https://github.com/FredHutch/VISCtemplates/issues/223),
    [\#224](https://github.com/FredHutch/VISCtemplates/issues/224))
- Updated names of people in template acknowledgements section
  ([\#234](https://github.com/FredHutch/VISCtemplates/issues/234))
- Explicitly include reference to data package version in template data
  package installation code
  ([\#257](https://github.com/FredHutch/VISCtemplates/issues/257))
- Include pdata object name and data package name in
  [`visc_load_pdata()`](https://fredhutch.github.io/VISCtemplates/reference/visc_load_pdata.md)
  error message
  ([\#253](https://github.com/FredHutch/VISCtemplates/issues/253))

Bug fixes

- Provide default CRAN mirror if missing in
  [`install_load_cran_packages()`](https://fredhutch.github.io/VISCtemplates/reference/install_load_cran_packages.md),
  e.g., in a child R session during knitting. Fixes ‘trying to use CRAN
  without setting a mirror’ error
  ([\#218](https://github.com/FredHutch/VISCtemplates/issues/218))
- Update `template.tex` so that `flextable` package can be used to
  create tables in PDF documents
  ([\#226](https://github.com/FredHutch/VISCtemplates/issues/226))
- Fix error when running `skeleton.Rmd` file interactively
  ([\#249](https://github.com/FredHutch/VISCtemplates/issues/249))
- Add ggplot2 loading to `visc_empty` PT report skeleton to avoid
  rendering error
  ([\#256](https://github.com/FredHutch/VISCtemplates/issues/256))
- Fix formatting issue in assay folder `README` template
  ([\#266](https://github.com/FredHutch/VISCtemplates/issues/266))

Improvements for package contributors and maintainers

- Update and clarify `CONTRIBUTING.md`
  ([\#269](https://github.com/FredHutch/VISCtemplates/issues/269))
- Auto-calculate unit test coverage on PRs and view results on Codecov
  ([\#250](https://github.com/FredHutch/VISCtemplates/issues/250))
- Reorganized and renamed files in `inst/` for clarity
  ([\#233](https://github.com/FredHutch/VISCtemplates/issues/233))
- Update installation of system dependencies and R packages on CI
  runners
  ([\#261](https://github.com/FredHutch/VISCtemplates/issues/261),
  [\#265](https://github.com/FredHutch/VISCtemplates/issues/265),
  [\#273](https://github.com/FredHutch/VISCtemplates/issues/273),
  [\#278](https://github.com/FredHutch/VISCtemplates/issues/278),
  [\#280](https://github.com/FredHutch/VISCtemplates/issues/280))
- Clean up invalid ORCID placeholder generated by usethis 3.0.0 that
  threw error on R version 4.5.x
  ([\#248](https://github.com/FredHutch/VISCtemplates/issues/248)), then
  revert once fixed in upstream usethis
  ([\#259](https://github.com/FredHutch/VISCtemplates/issues/259))

## VISCtemplates 1.3.2

Bug Fix

- Fix issue with insert_break() not inserting page breaks at times
  ([\#216](https://github.com/FredHutch/VISCtemplates/issues/216))

Other improvements

- Reconcile differences between empty report template and other report
  templates
  ([\#204](https://github.com/FredHutch/VISCtemplates/issues/204))
- Remove dependency on the full tidyverse, per best practices
  ([\#213](https://github.com/FredHutch/VISCtemplates/issues/213))

## VISCtemplates 1.3.1

Bug Fix

- Re-flip Fred Hutch and SCHARP header logos to fix regression from
  [\#196](https://github.com/FredHutch/VISCtemplates/issues/196),
  restoring intended logo positions in
  [\#195](https://github.com/FredHutch/VISCtemplates/issues/195)
  ([\#205](https://github.com/FredHutch/VISCtemplates/issues/205))

## VISCtemplates 1.3.0

Bug Fixes

- Fix major bug that broke PDF knitting on pandoc \>= 3.1.7
  ([\#159](https://github.com/FredHutch/VISCtemplates/issues/159))
- Fix bug with latex packages (specifically etex’s command) that broke
  PDF knitting
  ([\#160](https://github.com/FredHutch/VISCtemplates/issues/160))
- Fix bug that occurred when a report subdirectory did not already
  exist, and add unit test
  ([\#173](https://github.com/FredHutch/VISCtemplates/issues/173))
- Fix
  [`insert_break()`](https://fredhutch.github.io/VISCtemplates/reference/insert_break.md)
  to actually create a page break
  ([\#188](https://github.com/FredHutch/VISCtemplates/issues/188))
  - Update documentation to instruct users to use latex command instead
    in new code

Improvements to Report Templates

- Update header logo for SCHARP/Fred Hutch branding compliance
  ([\#195](https://github.com/FredHutch/VISCtemplates/issues/195))
- Update templates and documentation for using correct syntax for
  multiple citations
  ([\#191](https://github.com/FredHutch/VISCtemplates/issues/191))
- Add section number to References section in PDF output
  ([\#176](https://github.com/FredHutch/VISCtemplates/issues/176))
- Clarify expectations for Background section of report
  ([\#143](https://github.com/FredHutch/VISCtemplates/issues/143))
- Fix BAMA positivity call definition
  ([\#144](https://github.com/FredHutch/VISCtemplates/issues/144))
- Add Acknowledgments section to report templates
  ([\#153](https://github.com/FredHutch/VISCtemplates/issues/153))

Testing and Continuous Integration

- Create unit tests to test knit all report templates to PDF and Word
  ([\#168](https://github.com/FredHutch/VISCtemplates/issues/168),
  [\#182](https://github.com/FredHutch/VISCtemplates/issues/182),
  [\#186](https://github.com/FredHutch/VISCtemplates/issues/186),
  [\#187](https://github.com/FredHutch/VISCtemplates/issues/187),
  [\#192](https://github.com/FredHutch/VISCtemplates/issues/192))
  - Test locally via `devtools::test()`; files written to
    `testthat/_snaps`
  - On pull requests, test reports are written to file snapshots on
    GitHub Actions
- Add GitHub Actions runner to test statsrv compatibility by matching
  its R and pandoc versions
  ([\#172](https://github.com/FredHutch/VISCtemplates/issues/172))
- Add `interactive = FALSE` option to interactive functions to
  facilitate automated unit testing
  ([\#168](https://github.com/FredHutch/VISCtemplates/issues/168))
- Speed up GitHub Action that renders skeleton.Rmd
  ([\#166](https://github.com/FredHutch/VISCtemplates/issues/166))
  - But then remove it entirely once superseded by more thorough test
    knitting
    ([\#178](https://github.com/FredHutch/VISCtemplates/issues/178))

Documentation and UI Improvements

- Fix bad URL in GitHub setup instructions
  ([\#185](https://github.com/FredHutch/VISCtemplates/issues/185))
- Add guidance for where to install data packages
  ([\#154](https://github.com/FredHutch/VISCtemplates/issues/154))
- Add friendly error message to visc_load_pdata() when data package is
  not installed
  ([\#152](https://github.com/FredHutch/VISCtemplates/issues/152))
- Specify existence of NAb template in README and vignettes
  ([\#189](https://github.com/FredHutch/VISCtemplates/issues/189))

Package Maintenance

- Adjust filenames in R/ and tests/ to follow best practices
  ([\#175](https://github.com/FredHutch/VISCtemplates/issues/175),
  [\#179](https://github.com/FredHutch/VISCtemplates/issues/179))
- Respect existing getOption(‘repos’) instead of forcing CRAN
  installations
  ([\#163](https://github.com/FredHutch/VISCtemplates/issues/163))
- Adjust dependencies in DESCRIPTION
  ([\#164](https://github.com/FredHutch/VISCtemplates/issues/164))
- Update package authors and maintainer
  ([\#190](https://github.com/FredHutch/VISCtemplates/issues/190))
- Clean up latex template code, removing commented-out code and
  reorganizing for better readability
  ([\#196](https://github.com/FredHutch/VISCtemplates/issues/196))

## VISCtemplates 1.2.0

- Update Fred Hutch logo in Word and PDF templates
- Fix continuous integration issues (GitHub actions)
- New GitHub action to auto-generate empty report template in Word and
  PDF (for verifying format with PRs) and associated template fixes
- Fix double section numbering issue in Word doc template
- Add visc_load_pdata and DataPackageR to Rmd template code

## VISCtemplates 1.1.0

- Improvements to
  [`use_visc_report()`](https://fredhutch.github.io/VISCtemplates/reference/use_visc_report.md):
  - A new NAb assay template.
  - This function reminds the user to use VISC’s report naming
    convention.

## VISCtemplates 1.0.0

The new release number is bumped to 1.0.0 because this version
implements the structure needed for assay-specific templates.

- New feature:
  [`use_visc_report()`](https://fredhutch.github.io/VISCtemplates/reference/use_visc_report.md)
  creates a VISC report template with assay-specific R Markdown files.
- New vignette: a new vignette outlines how to set up a VISC analysis
  project
  ([`vignette("create_a_visc_analysis_project")`](https://fredhutch.github.io/VISCtemplates/articles/create_a_visc_analysis_project.md)).
- Changes to the PT report README to make it easier to use.
- Minor changes:
  - “\*.zip” added to the .gitignore template
  - \*.R template files created with
    [`create_visc_project()`](https://fredhutch.github.io/VISCtemplates/reference/create_visc_project.md)
    are saved to R/ in the analysis project template.
  - The study schema template is an R function.
  - New prompt with
    [`create_visc_project()`](https://fredhutch.github.io/VISCtemplates/reference/create_visc_project.md)
    asks about the project name.
  - Added to .tex template to help with antigen name formatting.
- Minor edits to template language and documentation throughout.

## VISCtemplates 0.3.4

- Bug fix: updated `bibliography.bib` file to fix citation format for R
  Core Team citation.

## VISCtemplates 0.3.3

- Bug fix: updated `bibliography.bib` file to fix issue with Mac using
  bib files.
- Updated `visc_report/skeleton.Rmd` file in preparation of bug fix
  being addressed in VISCfunctions

## VISCtemplates 0.3.2

- Bug fix: fixed pandoc error that complains about cslreferences.

## VISCtemplates 0.3.1

- Bug fix:
  - Fixed biber/bibtex issue with pdf output.

## VISCtemplates 0.3.0

- New “empty” report template without the boilerplate PT report text.
  - Go to `File > New File > Rmarkdown... > From Template` and select
    the “Empty Report” template.
  - Or use `template = "visc_empty"` argument in
    [`rmarkdown::draft()`](https://pkgs.rstudio.com/rmarkdown/reference/draft.html).
  - See the updated vignette for more info.
- Changes to `bibliography.bib` file.
  - Shortened file contains only citations used in VISC reports.
  - A project-level `bibliography.bib` file is written to the `docs/`
    directory. Previously there was one file generated for each report.
- New Github PR text links to the documentation for writing and code
  review.
- Bug fixes:
  - Footnote hyperlinks fixed: `Footnote text (^[MY_FOOTNOTE])`.

## VISCtemplates 0.2.0

- Changes to VISC Report (PDF & Word Output) template.
  - Example text updated.
  - Functions defined in report are now exported functions from
    {VISCtemplates}. Use
    [`insert_ref()`](https://fredhutch.github.io/VISCtemplates/reference/insert_ref.md)
    to insert a reference to a table or figure.
  - Vignette updated to reflect these changes.

## VISCtemplates 0.1.2

- Minor fix to the VISC report template for compatibility with pandoc
  upgrade.

## VISCtemplates 0.1.1

- Added a `NEWS.md` file to track changes to the package.
- Added `CONDUCT.md` and `CONTRIBUTING.md` to the package.
- Improved `README.Rmd`.
- You can now drop the VISC logo from the PT report template with
  `dropVISClogo: true`.
