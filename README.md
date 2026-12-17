# Roman Bulk Cutouts
Pipeline for simultaneous generation of multiple cutouts per ASDF file for conducting scientific research on strong gravitational lenses using Roman Space Telescope images.

This GitHub project is being built in the [Roman Research Nexus (RRN) environment](https://roman.science.stsci.edu/) using the framework of [SLSim](https://github.com/LSST-strong-lensing/slsim).

This repository provides the tools to near-simultaneously generate multiple cutouts from a given Roman image in ASDF format for the purpose of conducting strong gravitational lensing science with the Nancy Grace Roman Space Telescope. More functionalities, including the capability to simulate and inject sources into Roman images, will be added in future updates. All tools are open-source available.

## Cutout Bulk Generator Pipeline

The cutout bulk generator pipeline contained in the `cutout_generator_pipelines` folder provides a step-by-step overview of generating multiple cutouts from a given ASDF file. Due to the pipeline utilizing certain functionalities within the [Astrocut](https://github.com/spacetelescope/astrocut) package, it is required that the pipeline be run with 1.4.0 or later versions of Astrocut installed.

## Lens Simulator Pipelines

The three notebooks contained within the `lens_simulator_pipelines` folder are pipelines for generating simulated images of gravitational strong lensed and non-lensed objects. These notebooks were developed by Narayan Khadka and Yixuan Shao. All rights and credits go to the two original authors of these notebooks.

## Recommended Tutorials

The following list contains Jupyter Notebook tutorials provided by the [Roman Research Nexus (RRN) environment](https://roman.science.stsci.edu/) that were or will be used as references in the development of the pipeline. The following are the tutorials that were helpful in developing the pipeline:

- [Core Community Survey Simulations](https://github.com/spacetelescope/roman_notebooks/blob/main/notebooks/ccs_simulations/ccs_simulations.ipynb) by Tyler Desjardins
- [Roman Research Nexus Data Discovery and Access in the Cloud](https://github.com/spacetelescope/roman_notebooks/blob/main/notebooks/data_discovery_and_access/data_discovery_and_access.ipynb) by Will C. Schultz and Tyler Desjardins
- [Visualizing Data in Roman ASDF Files with `mathplotlib`](https://github.com/spacetelescope/roman_notebooks/blob/main/notebooks/data_visualization/data_visualization.ipynb) by Tyler Desjardins, Brett Morris, and R. Diaz
- [Creating Cutouts of Roman Data with Astrocut](https://github.com/spacetelescope/roman_notebooks/blob/main/notebooks/roman_cutouts/roman_cutouts.ipynb) by Thomas Dutkiewicz, Brian Cherinka, Sam Bianco, and Rosa Diaz
- [Simulating WFI Imaging Data with Roman I-Sim](https://github.com/spacetelescope/roman_notebooks/blob/main/notebooks/romanisim/romanisim.ipynb) by Sanjib Sharma, Tyler Desjardins, and Rosa Diaz
- [How to Open Roman Data Files (ASDF)](https://github.com/spacetelescope/roman_notebooks/blob/main/notebooks/working_with_asdf/working_with_asdf.ipynb) by Javier Sánchez, William Schultz, Tyler Desjardins, and Rosa Diaz
