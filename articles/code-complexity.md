# Code complexity

Test coverage shows which lines run during the tests. It doesn’t show
where the code is hardest to read and change.
[`glockr::glockr_report()`](https://mjfrigaard.github.io/glockr/) fills
that gap: it counts the lines, comments, and cyclomatic complexity of
each source file with [`scc`](https://github.com/boyter/scc), then
checks which functions are named in `tests/`.

``` r

report <- glockr::glockr_report("..")
report
#> <glockr_report> ggzoomer (R pkg)
#> Source:     23 files, 1364 SLOC, 58% comments
#> Tests:      test:code 0.23, 0/23 functions never named in tests
#> Complexity: 0.4 per 100 SLOC; top 20% of files hold 100%
#> Hotspot:    register_font.R (6)
#> DRYness:    0.91
#> Flags:      thin tests
```

## Metrics and thresholds

The table below compares each metric to the threshold that raises a
flag.

| Metric                   | Value                 | Flag when        |
|:-------------------------|:----------------------|:-----------------|
| Source files             | 23                    |                  |
| Source lines of code     | 1364                  |                  |
| Comment %                | 58                    | \< 15            |
| Test:Code                | 0.23                  | \< 0.5           |
| Untested functions       | 0/23                  | \> 30%           |
| Complexity per 100 SLOC  | 0.4                   |                  |
| Top 20% complexity share | 100%                  |                  |
| Most complex file        | `register_font.R` (6) | complexity \> 60 |
| Files over 300 SLOC      | 0                     | \> 0             |
| DRYness                  | 0.91                  | \< 0.6           |

Flags: thin tests.

## Most complex files

The table below lists the source files from the highest cyclomatic
complexity (the number of independent paths through the code) to the
lowest. `register_font.R` sits near the top because it holds
`register_font()`, which checks whether the regular and bold font files
exist before it registers the family or falls back to `sans`.

| File | Code | Comments | Complexity | Complexity per 100 lines | DRYness |
|:---|---:|---:|---:|---:|---:|
| register_font.R | 16 | 2 | 6 | 37.5 | 0.89 |
| theme_egirl.R | 74 | 39 | 0 | 0.0 | 0.90 |
| theme_darkacademia.R | 74 | 37 | 0 | 0.0 | 0.90 |
| theme_doomscroll.R | 74 | 37 | 0 | 0.0 | 0.89 |
| theme_asmr.R | 74 | 42 | 0 | 0.0 | 0.90 |
| theme_digicam.R | 74 | 38 | 0 | 0.0 | 0.90 |
| theme_indiesleaze.R | 74 | 37 | 0 | 0.0 | 0.89 |
| theme_ledstrip.R | 74 | 37 | 0 | 0.0 | 0.89 |
| theme_goblincore.R | 74 | 38 | 0 | 0.0 | 0.90 |
| theme_slime.R | 54 | 34 | 0 | 0.0 | 0.91 |
| theme_weirdcore.R | 54 | 34 | 0 | 0.0 | 0.91 |
| theme_coquette.R | 54 | 35 | 0 | 0.0 | 0.91 |
| theme_boba.R | 54 | 32 | 0 | 0.0 | 0.91 |
| theme_cleangirl.R | 54 | 36 | 0 | 0.0 | 0.91 |
| theme_liminal.R | 54 | 35 | 0 | 0.0 | 0.91 |
| theme_vinyl.R | 54 | 34 | 0 | 0.0 | 0.91 |
| theme_vaporwave.R | 54 | 34 | 0 | 0.0 | 0.91 |
| theme_frog.R | 54 | 34 | 0 | 0.0 | 0.91 |
| theme_coastal.R | 54 | 34 | 0 | 0.0 | 0.91 |
| theme_kidcore.R | 54 | 34 | 0 | 0.0 | 0.91 |
| theme_gorpcore.R | 54 | 34 | 0 | 0.0 | 0.91 |
| theme_tumbler.R | 54 | 35 | 0 | 0.0 | 0.91 |
| theme_cottagecore.R | 54 | 35 | 0 | 0.0 | 0.91 |

## Untested functions

Any function whose name never appears in a file under `tests/` is listed
below.

Every function is named in at least one test file.

This list comes from a name match, not line coverage. See
[`vignette("code-health")`](https://mjfrigaard.github.io/ggzoomer/articles/code-health.md)
for line coverage with `covr`.

## Reproducing the report

To run the report yourself, install `glockr` from GitHub and point it at
the package root:

``` r

# install.packages("pak")
pak::pak("mjfrigaard/glockr")
glockr::glockr_report(".")
```

`glockr` needs `scc` on the `PATH`. If `scc` lives somewhere else, set
`options(glockr.scc_path = "/path/to/scc")`.
