# Compile a RMarkdown into an Explorable Multiverse Analysis Report

Include the function in your setup code chunk to compile a RMarkdown
into an Explorable Multiverse Analysis Report

## Usage

``` r
knit_as_emar()
```

## Details

Explorable Multiverse Analysis Reports are interactive documents which
allow the user to interactively explore and look at each distinct
end-to-end analysis path within a multiverse analysis. The idea was put
forth by Dragicevic et al. (2019) in
[doi:10.1145/3290605.3300295](https://doi.org/10.1145/3290605.3300295) .
Tangle.js is used to provide interactivity and allow the toggle through
different specifications.
