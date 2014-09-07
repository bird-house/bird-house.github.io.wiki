## Milestone Livermore, December 2014

Minor release (0.2.x) for users including:

* updated Sphinx based documentation available on GitHub/readthedocs 
* unit and functional tests for UI and processes
* improved UI (wizard, map, catalog search, ...)
* first steps to WPS security and parallel processing
* IPython Notebook integration (for internal use)
* command-line UI to run WPS processes
* ...

## Milestone Utrecht, October 2014 

Initial release (0.2.x) ready for users, including the following features:

* installation from GitHub 
* updated installation documentation 
* ...

## Milestone Paris, September 2014

* Phoenix UI as WPS client with ESGF faceted search component and a wizard to chain WPS processes
* PyWPS based processing backend with supporting processes of Malleefowl
* WMS service (inculded in Thredds) for visualization of NetCDF files
* OGC CSW catalog service for published results and OGC WPS services
* ESGF data access with wget and OpenID
* Caching of accessed files from ESGF Nodes and Catalog Service
* WPS processes: cdo, climate-indices, ensemble data visualization, demo processes
* IPython environment for WPS processes
* initial unit tests for WPS processes
* Workflow engine Restflow for running processing chains. Currently there is only a simple workflow used: get data with wget - process data.
* Installation based on anaconda and buildout 
* buildout recipes (birdhousebuilder) available on PyPI to simplify installation and configuration of multiple WPS server
* Monitoring of all used services (WPS, WMS, CSW, Phoenix) with supervisor
* moved source code and documentation to Birdhouse on GitHub

## Hot topics

* WPS security
* Processing on multiple nodes
* Testing environment for WPS processes with unit tests and iPython Notebook
* Integration of additional data sources (CERA climate database, OGC data services like WCS and SOS, ...)
* ...
