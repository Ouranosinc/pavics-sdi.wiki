# Content

Note that there is material already developed by the Birdhouse team: http://birdhouse-workshop.readthedocs.io/en/latest/

I think it would be good to integrate our own training material with the Birdhouse stuff. 

## Pre-requisites

- Trainees
  - Basic Python
  - Laptop
- Ouranos
  - JupyterHub/JupyterLab instance with dependencies installed and account created for users
  - Notebooks with examples, tutorials and exercises
  - Test framework

## Prep work

Mourad has already installed a JupyterHub server on medus. Owslib is installed, we can test stuff. 


## Climate informatics landscape [1-2h]
Provide an overview of what other institutions are doing to improve how climate datasets are accessed and processed. The [presentation by Nils](https://www.overleaf.com/16185956kbnbzftsqbqv#/62090487/) is a good starting point. 
- Copernicus
- NASA EDAS
- Pangeo
- NCI
- Research platforms
- Canadian Geospatial Data Infrastructure
- GeoMet

## Standards for interoperability - overview [1.5h]
You've got all these different initiatives going, and one approach to make those different solutions accessible is to provide them through standards. 
- What's an API ?
- The Open Geospatial Consortium: what is it, how does it work ?
- WFS
- WMS
- WCS
- WPS
- SOS
- GDDS

## Hands-on exercices with clients [3h]
Practice accessing open climate resources (eg GeoMET) using different clients
- OWSlib (python)
- Matlab
- QGIS
- ArcGIS
- Requesting and displaying a polygon (JupyterLab?)

## PAVICS processes [3h]
- CDO processes 
- ICCLIM processes
- Subsetting and averaging processes
- Ensemble processing (if available)
- Access to ESGF catalog
- Run processes on PCIC downscaled data
- Run processes on EC station obs





  