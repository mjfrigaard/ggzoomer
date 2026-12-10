# Code health

## Tests

The unit tests (`testthat`) are in `tests/testthat/`, one test file for
each file in `R/`. The tests build each of the 22 themes (with the
`sans` font family so no system font is needed), check their colors, the
light and dark modes, and that a plot with the theme builds a grob
without error. `register_font()` is tested for its fallback to `sans`
when the font files are missing. Nothing is mocked.

Run the tests, then measure line coverage with `covr`:

``` r

testthat::test_local("..", reporter = "summary", stop_on_failure = FALSE)
#> register-font: ..
#> theme-asmr: ........
#> theme-boba: ....
#> theme-cleangirl: ....
#> theme-coastal: ....
#> theme-coquette: ....
#> theme-cottagecore: ....
#> theme-darkacademia: ........
#> theme-digicam: ........
#> theme-doomscroll: ........
#> theme-egirl: ........
#> theme-frog: ....
#> theme-goblincore: ........
#> theme-gorpcore: ....
#> theme-indiesleaze: ........
#> theme-kidcore: ....
#> theme-ledstrip: ........
#> theme-liminal: ....
#> theme-slime: ....
#> theme-tumbler: ....
#> theme-vaporwave: ....
#> theme-vinyl: ....
#> theme-weirdcore: ....
#> 
#> ══ DONE ════════════════════════════════════════════════════════════════════════
```

``` r

cov <- covr::package_coverage("..")
cov
#> ggzoomer Coverage: 99.48%
#> R/register_font.R: 55.56%
#> R/theme_asmr.R: 100.00%
#> R/theme_boba.R: 100.00%
#> R/theme_cleangirl.R: 100.00%
#> R/theme_coastal.R: 100.00%
#> R/theme_coquette.R: 100.00%
#> R/theme_cottagecore.R: 100.00%
#> R/theme_darkacademia.R: 100.00%
#> R/theme_digicam.R: 100.00%
#> R/theme_doomscroll.R: 100.00%
#> R/theme_egirl.R: 100.00%
#> R/theme_frog.R: 100.00%
#> R/theme_goblincore.R: 100.00%
#> R/theme_gorpcore.R: 100.00%
#> R/theme_indiesleaze.R: 100.00%
#> R/theme_kidcore.R: 100.00%
#> R/theme_ledstrip.R: 100.00%
#> R/theme_liminal.R: 100.00%
#> R/theme_slime.R: 100.00%
#> R/theme_tumbler.R: 100.00%
#> R/theme_vaporwave.R: 100.00%
#> R/theme_vinyl.R: 100.00%
#> R/theme_weirdcore.R: 100.00%
```

``` r

covr::zero_coverage(cov)
#>            filename     functions line value
#> 6 R/register_font.R register_font   12     0
#> 7 R/register_font.R register_font   13     0
#> 8 R/register_font.R register_font   15     0
#> 9 R/register_font.R register_font   17     0
```

Write the coverage as a markdown table:

``` r

cat(covr::coverage_to_markdown(cov), sep = "\n")
```

| File                   | Coverage |
|:-----------------------|---------:|
| Total                  |   99.48% |
| R/register_font.R      |   55.56% |
| R/theme_asmr.R         |  100.00% |
| R/theme_boba.R         |  100.00% |
| R/theme_cleangirl.R    |  100.00% |
| R/theme_coastal.R      |  100.00% |
| R/theme_coquette.R     |  100.00% |
| R/theme_cottagecore.R  |  100.00% |
| R/theme_darkacademia.R |  100.00% |
| R/theme_digicam.R      |  100.00% |
| R/theme_doomscroll.R   |  100.00% |
| R/theme_egirl.R        |  100.00% |
| R/theme_frog.R         |  100.00% |
| R/theme_goblincore.R   |  100.00% |
| R/theme_gorpcore.R     |  100.00% |
| R/theme_indiesleaze.R  |  100.00% |
| R/theme_kidcore.R      |  100.00% |
| R/theme_ledstrip.R     |  100.00% |
| R/theme_liminal.R      |  100.00% |
| R/theme_slime.R        |  100.00% |
| R/theme_tumbler.R      |  100.00% |
| R/theme_vaporwave.R    |  100.00% |
| R/theme_vinyl.R        |  100.00% |
| R/theme_weirdcore.R    |  100.00% |

Add branch coverage to see which branches of each `if` and
[`switch()`](https://rdrr.io/r/base/switch.html) the tests take:

``` r

options(covr.branch_coverage = TRUE)
cov <- covr::package_coverage("..")
```

``` r

knitr::kable(covr::tally_coverage(cov, by = "branch"), row.names = FALSE)
```

| filename          | functions     | line | column | branch | label | value |
|:------------------|:--------------|-----:|-------:|-------:|:------|------:|
| R/register_font.R | register_font |    6 |      3 |      1 | TRUE  |     1 |
| R/register_font.R | register_font |    6 |      3 |      2 | FALSE |     1 |
| R/register_font.R | register_font |    9 |      3 |      1 | TRUE  |     2 |
| R/register_font.R | register_font |    9 |      3 |      2 | FALSE |     0 |
| R/register_font.R | register_font |   12 |      3 |      1 | TRUE  |     0 |
| R/register_font.R | register_font |   12 |      3 |      2 | FALSE |     0 |

[`vignette("code-complexity")`](https://mjfrigaard.github.io/ggzoomer/articles/code-complexity.md)
covers the size and complexity of the code.
