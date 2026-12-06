# Roman Cutouts
Cutout generation pipelines for Roman Space Telescope images.

This GitHub project is being built in the [Roman Research Nexus (RRN) environment](https://roman-docs.stsci.edu/data-handbook/roman-research-nexus) using the framework of [SLSim](https://github.com/LSST-strong-lensing/slsim).

This repository provides the cutout generation tools for the purpose of conducting strong gravitational lensing science with the Nancy Grace Roman Space Telescope. All tools are open-source available.

## Cutout Generator Pipeline

The cutout generator pipeline contained in the `pipelines` folder provides a step-by-step overview of generating cutouts from a given ASDF file. Due to the pipeline utilizing certain functionalities within the [Astrocut](https://github.com/spacetelescope/astrocut) package, it is required that the pipeline be run with 1.4.0 or later versions of Astrocut installed.

## Tutorials

The tutorials contained in the `tutorials` folder contain multiple Jupyter Notebook files that were or will be used as references in the development of the pipeline. Said tutorials are also available in the Roman Research Nexus for viewing and demonstration purposes.

- Free software: MIT license
