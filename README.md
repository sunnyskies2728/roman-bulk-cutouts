# Roman Bulk Cutouts
Pipeline for simultaneous generation of multiple cutouts per ASDF file for conducting scientific research on strong gravitational lenses using Roman Space Telescope images.

This GitHub project is being built in the [Roman Research Nexus (RRN) environment](https://roman.science.stsci.edu/) using the framework of [SLSim](https://github.com/LSST-strong-lensing/slsim).

This repository provides the tools to near-simultaneously generate multiple cutouts from a given Roman image in ASDF format for the purpose of conducting strong gravitational lensing science with the Nancy Grace Roman Space Telescope. More functionalities, including the capability to simulate and inject sources into Roman images, will be added in future updates. All tools are open-source available.

## Cutout Generator Pipeline

The cutout generator pipeline contained in the `pipelines` folder provides a step-by-step overview of generating cutouts from a given ASDF file. Due to the pipeline utilizing certain functionalities within the [Astrocut](https://github.com/spacetelescope/astrocut) package, it is required that the pipeline be run with 1.4.0 or later versions of Astrocut installed.

## Tutorials

The notebooks contained in the `tutorials` folder contain multiple Jupyter Notebook tutorial that were or will be used as references in the development of the pipeline. These notebooks were copied over from the [Nancy Grace Roman Space Telescope Notebooks](https://github.com/spacetelescope/roman_notebooks.git) GitHub repository, which is designed for use with the [Roman Research Nexus (RRN) environment](https://roman.science.stsci.edu/). The list of notebooks that were copied for use are as follows:

- [Core Community Survey Simulations](https://github.com/spacetelescope/roman_notebooks/blob/main/notebooks/ccs_simulations/ccs_simulations.ipynb) by Tyler Desjardins
- [Roman Research Nexus Data Discovery and Access in the Cloud](https://github.com/spacetelescope/roman_notebooks/blob/main/notebooks/data_discovery_and_access/data_discovery_and_access.ipynb) by Will C. Schultz and Tyler Desjardins
- [Visualizing Data in Roman ASDF Files with `mathplotlib`](https://github.com/spacetelescope/roman_notebooks/blob/main/notebooks/data_visualization/data_visualization.ipynb) by Tyler Desjardins, Brett Morris, and R. Diaz
- [Creating Cutouts of Roman Data with Astrocut](https://github.com/spacetelescope/roman_notebooks/blob/main/notebooks/roman_cutouts/roman_cutouts.ipynb) by Thomas Dutkiewicz, Brian Cherinka, Sam Bianco, and Rosa Diaz
- [Simulating WFI Imaging Data with Roman I-Sim](https://github.com/spacetelescope/roman_notebooks/blob/main/notebooks/romanisim/romanisim.ipynb) by Sanjib Sharma, Tyler Desjardins, and Rosa Diaz
- [How to Open Roman Data Files (ASDF)](https://github.com/spacetelescope/roman_notebooks/blob/main/notebooks/working_with_asdf/working_with_asdf.ipynb) by Javier Sánchez, William Schultz, Tyler Desjardins, and Rosa Diaz
