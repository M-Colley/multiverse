# Package index

## Package overview

Overview of multiverse.

- [`multiverse-package`](https://abhsarma.github.io/multiverse/reference/multiverse-package.md)
  : 'Explorable Multiverse' Data Analysis and Reports in R

## Defining and running a multiverse analysis

Creating and adding code to the multiverse object for concise multiverse
analysis

- [`multiverse()`](https://abhsarma.github.io/multiverse/reference/multiverse.md)
  [`is_multiverse()`](https://abhsarma.github.io/multiverse/reference/multiverse.md)
  [`is.multiverse()`](https://abhsarma.github.io/multiverse/reference/multiverse.md)
  : Create a new multiverse object
- [`branch`](https://abhsarma.github.io/multiverse/reference/branch.md)
  : Define multiple analysis paths for a step in the multiverse
- [`inside()`](https://abhsarma.github.io/multiverse/reference/inside.md)
  : Pass code into the multiverse
- [`%when%`](https://abhsarma.github.io/multiverse/reference/conditionals.md)
  : Define constraints for combinations of analysis paths in the
  multiverse

## Interacting with the multiverse

Interact and inspect the multiverse to get an overview of the different
branches / analysis combinations defined

- [`` `$`( ``*`<multiverse>`*`)`](https://abhsarma.github.io/multiverse/reference/accessors.md)
  [`` `$<-`( ``*`<multiverse>`*`)`](https://abhsarma.github.io/multiverse/reference/accessors.md)
  [`expand()`](https://abhsarma.github.io/multiverse/reference/accessors.md)
  [`size()`](https://abhsarma.github.io/multiverse/reference/accessors.md)
  [`code()`](https://abhsarma.github.io/multiverse/reference/accessors.md)
  [`parameters()`](https://abhsarma.github.io/multiverse/reference/accessors.md)
  [`conditions()`](https://abhsarma.github.io/multiverse/reference/accessors.md)
  [`extract_variable_from_universe()`](https://abhsarma.github.io/multiverse/reference/accessors.md)
  : Accessing contents of the multiverse object
- [`print(`*`<multiverse>`*`)`](https://abhsarma.github.io/multiverse/reference/print.md)
  : Accessing contents of the multiverse object
- [`extract_variables()`](https://abhsarma.github.io/multiverse/reference/extract_variables.md)
  : Extract variables and objects from the multiverse
- [`mulitiverse_code_block`](https://abhsarma.github.io/multiverse/reference/mulitiverse_code_block.md)
  : Create custom code blocks for multiverse analysis

## Executing the multiverse

Execute specific or the entire multiverse

- [`execute_multiverse()`](https://abhsarma.github.io/multiverse/reference/execute.md)
  [`execute_universe()`](https://abhsarma.github.io/multiverse/reference/execute.md)
  : Execute parts of, or the entire multiverse

## Exporting results

Export the results of the multiverse. Some of the functions are designed
to export the code, dataset, and results in a JSON format which is
compatible with Milliways, an interactive visualisation tool for
multiverse analysis

- [`export_results_json()`](https://abhsarma.github.io/multiverse/reference/export_json.md)
  [`export_results_dist_json()`](https://abhsarma.github.io/multiverse/reference/export_json.md)
  [`export_code_json()`](https://abhsarma.github.io/multiverse/reference/export_json.md)
  [`export_data_json()`](https://abhsarma.github.io/multiverse/reference/export_json.md)
  : Exporting results from a multiverse analysis to JSON
- [`knit_as_emar()`](https://abhsarma.github.io/multiverse/reference/knit_as_emar.md)
  : Compile a RMarkdown into an Explorable Multiverse Analysis Report

## Multiverse internals

Internals functions for processing the multiverse

- [`parse_multiverse()`](https://abhsarma.github.io/multiverse/reference/parse_multiverse.md)
  : Parse the multiverse syntax to identify branches
- [`get_code()`](https://abhsarma.github.io/multiverse/reference/get_code.md)
  : Code corresponding to a single analysis
- [`style_multiverse_code()`](https://abhsarma.github.io/multiverse/reference/stylise_code.md)
  : Stylises the code of multiverse for printing

## Datasets

Datasets that have been used in previous and current examples of
multiverse analysis

- [`durante`](https://abhsarma.github.io/multiverse/reference/durante.md)
  : Survey to study the effect of fertility on religiosity and political
  attitudes
- [`userlogs`](https://abhsarma.github.io/multiverse/reference/userlogs.md)
  : Userlogs
- [`hurricane`](https://abhsarma.github.io/multiverse/reference/hurricane.md)
  : Survey to study the effect of fertility on religiosity and political
  attitudes
- [`vis_correlation`](https://abhsarma.github.io/multiverse/reference/vis_correlation.md)
  : Participants responses in the study by Harrison et al., "Ranking
  Visualizations of correlation according to Weber's law"
