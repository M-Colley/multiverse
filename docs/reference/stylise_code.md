# Stylises the code of multiverse for printing

Stylises the code declared with a multiverse object according to the
tidyverse style guide.

## Usage

``` r
style_multiverse_code(.code)
```

## Arguments

- .code:

  a quoted (or unevaluated) expression surrounded; usually the
  expression within a single multiverse code block or inside function.

## Value

an object of class vertical

## Details

Since multiverse captures unevaluated expressions, the formatting is not
preserved. However, if we want to view the code that is delcared for a
particular multiverse analysis, the lack of formatting would lead to
difficulty in readability. \`style_multiverse_code\` is primarily
intended for internal use to stylise the output based on the tidyverse
style guide and custom rules necessary for multiverse.
