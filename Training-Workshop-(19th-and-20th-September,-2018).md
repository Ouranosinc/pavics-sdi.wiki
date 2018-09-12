# Content

**A GitHub repository for source material relevant to the workshop can be found here:**

**https://github.com/Ouranosinc/pavics-ogc-training**

_Note that there is material already developed by the Birdhouse team: http://birdhouse-workshop.readthedocs.io/en/latest/_

I think it would be good to integrate our own training material with the Birdhouse stuff. 

## Pre-requisites

- Trainees
  - Basic understanding of Python (2 or 3)
  - ~Anaconda/Miniconda3~ (Easier to manage with PyCharm)
  - QGIS
  - PyCharm - Community Edition (see Training)
  - Laptop
- Ouranos
  - JupyterHub/JupyterLab instance with dependencies installed and account created for users
  - Notebooks with examples, tutorials and exercises
  - Test framework

## Prep work

Mourad has already installed a JupyterHub server on Medus. OWSlib is installed, we can test stuff. 

**It would be good to send out a survey to get a sense of what participants are expecting. A link to one can be found here: https://docs.google.com/forms/d/1SYen8EZ_WQpaUB5xMYDGRifOsJKwr7gbV4w-DbcrcIU/edit**


## Day 1 AM: Climate informatics landscape [1h] (DH, TJS)
Provide an overview of what other institutions are doing to improve how climate datasets are accessed and processed. The [presentation by Nils](https://www.overleaf.com/16185956kbnbzftsqbqv#/62090487/) is a good starting point. 
See _Climate Informatics Landscape_ in google slides.

Topics:
- [x] Open Source/Data Movement (TJS)
- [x] Copernicus
- [x] NASA EDAS (TJS)
- [ ] NCAR (TJS)
- [ ] Pangeo
- [x] NCI
- [ ] Research platforms
- [ ] Canadian Geospatial Data Infrastructure (TJS)
- [ ] GeoMet
- [ ] Intro to PAVICS: What do we gain from it?

## Day 1 AM: Standards for interoperability - overview [1.5h] (TL, TJS)
You've got all these different initiatives going, and one approach to make those different solutions accessible is to provide them through standards. 
See _Standards for Interoperability_ in google slides.

Topics: 
- [x] What's an API ? (TJS)
- [x] The Open Geospatial Consortium: what is it, how does it work ? (TJS)
- [x] WFS (TL)
- [x] WMS (TL)
- [x] WCS (TL)
- [x] WPS (TL)
- [ ] ~SOS~ --> Seems overkill
- [ ] ~GDDS~ --> Seems overkill

## Day 1 PM: Hands-on exercices with clients [3h]
Practice accessing open climate resources (eg GeoMET) using different clients
Write as Jupyter notebooks in the birdhouse-workshop repo.
See https://github.com/bird-house/birdhouse-workshop/blob/master/tutorials/31_owslib/owslib-wps.ipynb

- [ ] OWSlib (Python) (DH)
- [ ] Fiona / GeoPandas (Python) (TJS)
- [ ] Matlab (TL - is there a client? TODO : check if matlab client available for jupyter)
- [ ] QGIS (TJS, TL)
- [ ] ArcGIS (TL)
- [ ] Requesting and displaying a polygon (JupyterLab? Won't be installed. Only JupyterHub is currently installed.) (TJS)

## Day 1 Evening
- [ ] Organize social event (pick location, make reservations, etc). 


## Day 2 AM: Writing WPS processes with PyWPS [3h] (TJS)

Notebook ?

Topics: 
- [ ] Study simple processes [15m]
- [ ] Process definition [5m]
- [ ] Inputs definition [10m]
- [ ] Output definition [5m]
- [x] PyCharm installation (or other? Anaconda --> Spyder IDE?)
- [ ] PyCharm and Conda training [40m] (TJS)
- [ ] Writing a process + exercices [30m]
- [ ] Testing processes + exercices [30m]
- [ ] Development workflow [45m] (TJS)
  - [ ] GitHub intro
  - [ ] Submitting issues
  - [ ] Submitting a pull request to github
  - [ ] Reviewing code
  - [ ] Automated testing tools 
 
## Day 2 PM: PAVICS processes [1h]

Present a few examples of programmatic workflows (access, subset, indices, download, mapping). 
Create exercices based on that...

Hands-on exercises
- [ ] CDO processes (cat,...) (TL)
- [ ] ICCLIM processes (TL)
- [ ] Subsetting and averaging processes (TL)
- [ ] Access to ESGF catalog ??? 
- [ ] Run processes on nrcan data (TL)
- [ ] Run processes on EC station obs ???? (TL)

## Day 2 PM: PAVICS user interface (TJS)

Topics: 
- [ ] UI tour
- [ ] Search data
- [ ] Visualize netCDF files
- [ ] Launch processes
- [ ] Workflows
- [ ] Monitor execution

## Day 2 PM: Feedback

Collect feedback from participants
- [ ] SurveyMonkey? Google Form?