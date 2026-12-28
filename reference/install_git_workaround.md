# Wrapper to use [`remotes::install_git()`](https://remotes.r-lib.org/reference/install_git.html) on network drive paths

Wrapper to use
[`remotes::install_git()`](https://remotes.r-lib.org/reference/install_git.html)
on network drive paths

## Usage

``` r
install_git_workaround(repo_path, ...)
```

## Arguments

- repo_path:

  Path to `.git` repo of (data)package to install

- ...:

  Additional arguments passed to
  [`remotes::install_git()`](https://remotes.r-lib.org/reference/install_git.html)

## Value

Called for package installation side effect
