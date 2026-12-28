# Construct paths

Requires one-time setup of environment variables
`VISCTEMPLATES_NETWORKS_PATH`, `VISCTEMPLATES_TRIALS_PATH`, and/or
`VISCTEMPLATES_DATAPACKAGE_PATH` in your `.Renviron` file. To do this,

1.  Open your `.Renviron` file for editing in Rstudio with
    [`usethis::edit_r_environ()`](https://usethis.r-lib.org/reference/edit.html)

2.  Add needed line(s) to `.Renviron` defining
    `VISCTEMPLATES_NETWORKS_PATH`, `VISCTEMPLATES_TRIALS_PATH`, and/or
    `VISCTEMPLATES_DATAPACKAGE_PATH` to reflect your operating system,
    drive mappings, and datapackage install location. Only use the
    forward slash `/` as a path separator and do not use a trailing `/`.
    Typical settings:

    - Windows


          VISCTEMPLATES_NETWORKS_PATH="N:"
          VISCTEMPLATES_TRIALS_PATH="T:"
          VISCTEMPLATES_DATAPACKAGE_PATH="H:/datapackages"

    - macOS


          VISCTEMPLATES_NETWORKS_PATH="/Volumes/networks"
          VISCTEMPLATES_TRIALS_PATH="/Volumes/trials"
          VISCTEMPLATES_DATAPACKAGE_PATH="/Volumes/kmacphee/RLib"

    - Linux


          VISCTEMPLATES_NETWORKS_PATH="/networks"
          VISCTEMPLATES_TRIALS_PATH="/trials"
          VISCTEMPLATES_DATAPACKAGE_PATH="/home/username/datapackages"

3.  Save the file

4.  Restart your R session (in Rstudio: `Session` \> `Restart R`)

5.  The function should now work for constructing paths

## Usage

``` r
networks_path(...)

trials_path(...)

datapackage_path(...)
```

## Arguments

- ...:

  additional path components passed to
  [`file.path()`](https://rdrr.io/r/base/file.path.html); appended after
  the networks, trials, or datapackage root path defined in your
  `.Renviron` file

## Value

Character; the concatenated path
