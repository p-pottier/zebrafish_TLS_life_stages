# Thermal bottlenecks in the fish life cycle are methodological artefacts

This repository contains the data and code to reproduce the results from Pottier et al. (2026) Thermal bottlenecks in the fish life cycle are methodological artefacts.

We ran four experiments on early embryos, late embryos and larvae:

* Experiment 1: survival to hatching of embryos held at constant temperatures from fertilisation (LT50).
* Experiment 2: CTmax of late embryos and larvae at different ramping rates.
* Experiment 3: survival of all three life stages after exposures to constant temperatures for fixed durations (lethal thermal death time curves).
* Experiment 4: time to incapacitation of late embryos and larvae at constant temperatures (sublethal thermal death time curves).

A rendered version of the code is available in `R/zebrafish_life_stages_analysis.html`, or on this webpage: https://p-pottier.github.io/zebrafish_TLS_life_stages/. This document contains headers and tabs to help navigate through the code. On the left hand side, you also have a toggle to change from dark to light theme.

Below is a description of the different folders and their content.

Please feel free to contact Patrice Pottier (patrice.pottier@bioenv.gu.se) if you need assistance navigating these documents.

## **R/**

* `Data_analysis_zebrafish_life_stages.qmd`: Code for all analyses, tables and figures. All paths are relative to the root of the repository.

* `zebrafish_life_stages_analysis.html`: Rendered version of the file above. It contains the code and all results, and can be opened in any web browser.

* `Conceptual_figures.qmd` and `conceptual_figures.html`: Code for the figure presenting the experimental design and predictions (Fig. S1).

## **data/**

* `data_zebrafish_TDT.xlsx`: Raw data from the four experiments, and daily temperature records from the fish facility. Each experiment is in a separate sheet.

* `pico_data/`: Temperatures recorded by the loggers during each trial (one file per recording).

* `README.md`: Description of each sheet, column and logger file.

## **output/**

* `models/`: Fitted models (`.rds` files). The analysis file loads these models instead of fitting them again, which saves several hours. Note that models are fitted again if these files are deleted, or if the data or the model code are changed.

## **fig/**

Figures presented in the main text and the supplementary information. All figures are produced by the code in `R/`.

## Running the code

To reproduce the analyses, open `Zebrafish_TLS_life_stages.Rproj` and render `R/Data_analysis_zebrafish_life_stages.qmd`. This takes about ten minutes when the fitted models are available.

We ran the analyses with R 4.6.2, brms 2.24.0, CmdStan 2.40.0 and bayesTLS 1.3.0. All package versions are listed at the end of the rendered file.

## Licence

Code: MIT (see `LICENSE`). Data and figures: CC BY 4.0.
