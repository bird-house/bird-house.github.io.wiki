# Abstract:

As the number of scientific studies and policy decisions requiring tailored climate information continues to increase, the demand for support from climate service centers to provide the latest information in the format most helpful for the end-user is also on the rise. Ouranos, being one such organization based in Montreal, has partnered with the Centre de recherche informatique de Montreal (CRIM) to develop a platform that will offer climate data products that have been identified as most useful for users through years of consultation. Funded by CANARIE, the PAVICS platform
is built as modular free and open source (FOSS) components that target the various requirements of climate data analysis.

PAVICS relies on Birdhouse, a collection of Python components to support data processing in the climate science community created by the German Climate Computing Centre (DKRZ) and Institut Pierre-Simon-Laplace (IPSL). Birdhouse exposes Open Geospatial Consortium (OGC) Web Processing Service (WPS) standard-based interfaces. One of these WPS, Flyingpigeon, contains a variety of processes and workflows used in climate impact or extreme weather event studies. Recents projects at CRIM and DKRZ advanced computing capabilities, application packaging, deployment processes and security, while enabling Earth Observation (EO) processes relevant to climate science and sustainable
development in institutions like GIZ.

This workshop aims to: share know-how and architectural approaches on middleware, services and research platforms; provide hands-on coding sessions to improve software components; state on practices to adopt for collaborative FOSS development; explore and align current and upcoming software development projects; strengthen Canada-Germany collaboration in Earth Sciences for scientifc communities and sustainable
development.

# Location

At [Ouranos](https://www.ouranos.ca/en/contact/) / [CRIM](http://www.crim.ca/en/contact-us) in Montreal, Canada

streamlined sessions can be joined remotly with: use Zoom meeting (instructios comming soon)


# Traveling

Hotel recommendation near Ouranos: 
* [Best Western Ville Marie](https://www.expedia.ca/fr/Montreal-Hotels-Best-Western-Ville-Marie-Montreal-Hotel-Suites.h563088.Description-Hotel), about $109.
* 12-15 minute subway ride to CRIM. 
* Plan about $10 per day for travel by subway.

Travel documents:
* [Electronic Travel Authorization](https://www.canada.ca/en/immigration-refugees-citizenship/services/visit-canada/entry-requirements-country.html) (eTA) to board flight to Canada.
* [Hint: 0 or O in Passport (German)](https://www.estas.de/reisepassnummer-o-oder-0)


# Date

2018-02-12 - 2018-02-15

# Attending

* @Tom
* @David
* @Carsten
* @Nils ;-)

# Agenda: 


# Possible Topics

Technical Topics:

* Working on a common code base for Web Processing Services used in our various projects (PAVICS, Copernicus, ...).
* Having a common bird like Flyingpigeon and/or tailor new birds (e.g. "goose" for EO processes with satellite data).
* integration  of SNAP toolboxes http://forum.step.esa.int/
* streamline flyingpigeon 
* Working on a common WPS security middleware (twitcher).
* Extend WPS middleware (twitcher) for job monitoring etc ... (currently phoenix is _misused_ for this).
* Merge codes from birds forks which can be commonly used ... not project-only specific.
* A common WPS client for development purposes? 
* Concepts for container orchestration.
* How to write good documentation?
* release cycle / development workflow
* Improving deployment: using Ansible ... Buildout becomes obsolete.
* Conda: How to survive dependency hell and support conda-forge.
* How do we organize birds? By theme or requirements?
* We have the need for a shared Python library with functionality used by more than one bird. Might be called "Feathers".

Non-Technical Topics:

* Harnessing BIG DATA / CYBER STRUCTURES for sustainable development
* presents at FOSS4G 

Coding Sprint Topics:

* Working on shared Python library "Feathers".
* Clean up the birds and tune them ... resulting in a bird that feels good for Ouranos/CRIM. We may have a split by technology (pure Python, R, ...). Also by production/project related birds and experimental exploration.

# Things discussed

# Things done

# Ideas to follow up


