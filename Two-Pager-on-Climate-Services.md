Basic explanation of how we think birdhouse and WPS services in general can play a meaningful role in the development and delivery of climate services worldwide.

**Targeted audience:** funders? programmers? climate service providers? civil servants? climate scientists?

**Objective:** share our vision? get support? draw collaborators?

## Brainstorming ideas

* Science progresses through increased specialization, which at the same time creates obstacle for collaboration. There is a need for improved mechanisms facilitating collaboration. 
* Climate services are very often multidisciplinary, for example the impacts of climate change on forest fires. The infrastructure delivering those services should thus facilitate transdisciplinary collaborations.
* A lot of time is dedicated to the development of climate services, yet their application often only targets a few regions due to time and budget constraints. An infrastructure that would automate _production_ would unlock reuse by others and accelerate truly innovative R&D.
* Delivering climate services requires expertise and computational infrastructure (mostly bandwidth & storage), limiting its use by the developing countries that often need it the most. A climate service architecture that binds a "local problem definition" with international capacity for problem solving would level the playing field.
* The Paris Agreement requires developed countries to support developing countries in their adaptation to climate change.
* Many countries are in the process of developing national _virtual labs_ as a mechanism to support and boost research output. If these labs were interoperable it could open the door to large scale international collaboration. 
* It is unrealistic to think that researchers could all use the same data format and programming language. What is needed is a common, shared interface, linking different hardware and software platforms. 
* Data providers are nowadays limited by bandwidth. It would thus make sense for them to allow computation on-site that reduce the amount of data transferred to users. 
* The text should probably include a "Who we are" section. 
* The text should probably include a section on OGC standards.
* Subsetting allows ensemble regional datasets to be created on demand from arbitrary global data improving localized uncertainty characterizations while minimizing data transfer and local storage requirements.
* The climate services backend is built with performance and memory contraints in mind allowing processes to scale as data resolution requirements become more demanding.
* Each WPS component is fully open source allowing collaboration on and contribution to each component in the software stack.

## Visual

* A interconnected network of providers whose data and services can be operated by users.
  * Climate data provider + subsetter service
  * Remote sensing data provider + interpretation service + subsetter service
  * Climate service provider + future projections combining climate and remote sensing data
  * User in developing country

# Title
* The IT Landscape for Climate Services
* An International Architecture for Climate Service Development and Delivery

## Context
* What are climate services
* How climate services are offered now
* What challenges they face

Climate services usually refer to the production of information that improves people's understanding of climate change and its impacts. An objective of these services is to support a proactive evidence-based adaptation to climate change, and avoid knee-jerk reactions to catastrophes. Climate services can be about health, engineering, forestry, agriculture, tourism, finance, energy and any other sector depending on climate conditions. Because they sit at the interface between climate science and various sectors, they are usually the outcome of teamwork including climate scientists, sector specialists and facilitators. These facilitators are often science generalists with a solid background in climate science as well as formal training or experience in two or three sectors. Decision-makers rely on them to come up with information products that are both scientifically defensible, understandable and useful. Offering climate services is a balancing act: on one hand climate scientists rightfully ask that climate services reflect the state-of-the-art in climate science, while on the other hand decision-makers want information that has been vetted and verified, but also simple enough to be understood by their constituents. 

As the need for climate change adaptation becomes more urgent, countries are increasingly setting up climate service centres. These organisations usually include climate scientists, sector experts or liaison agents and a core team of climate services specialists or facilitators. Climate services are typically created by feeding future climate scenarios into impact models that describe sector specific impacts. A typical example is an hydropower producer wanting to know whether more or less water will flow into its reservoirs and how this will affect electricity generation. In this case, future climate scenarios generated by climate models would feed into an energy model calibrated on past observations. Climate services are thus an hybrid creature made of historical and future climate information feeding into sector specific know-how. 

The challenge these climate service specialists face amounts to condensing huge volumes of scientific data into graphics that are easy to understand by a layperson. Already, the data generated by all the climate models is too big to be hosted by a single modeling centre and is distributed over the world. With the next generation of models, and the next wave of satellites, climate services are turning into a big data problem, for which the we'll tools that scale. 

## Web Processing Services

The [Open Geospatial Consortium](www.opengeospatial.org) is a consortium of over 500 hundred companies, government agencies and universities working together to reach consensus on web standards. Adherence to standards facilitate the reuse of software and the interoperability of systems, no matter the technology behind. One such standard called Web Processing Services (WPS) describes how requests to and responses from web servers should be constructed to process geospatial data. This allows service providers to develop algorithms using their favorite hardware and software, and then wrap it inside a WPS layer to offer it to the world. External users can then call the service by sending some inputs, and get a response containing the output. 

There are now many groups in Europe and the US developing climate services using the WPS standard.  An example of a climate service could be a process taking as inputs temperature and precipitation time series and returning a frost risk index for vineyards. The algorithm, developed in a collaboration between climate scientists and agronomers, would be wrapped in a WPS interface and offered through a web server. Users could then send URLs of files storing the input data and the process would run on the server and return the frost index. 

This service delivery approach relieves the users of the installation of code, which for complex algorithms can be a challenge. It also relieves the users of maintaining hardware and storage for the underlying data. Because the algorithm's performance and validity is public, there is an incentive for the service provider to thoroughly test, validate and improve it. In fact, the service model creates a pipeline for innovation, where researchers develop new and improved 

Developers can specialize in improving services, knowing that 


Users that are neither programmers nor climatologists could then feed climate model simulations into the process and get an idea of which areas might become fit or unfit for wine production in the future. 

This type of analysis is currently being done by climate service providers. It requires a close collaboration between climatologists and domain experts, is usually done for one specific project and applied to one specific region. Even if the code is open-source, By encapsulating this process into a WPS service,

it becomes possible for the climatologist or domain expert to re-use

agronomers to define the frost index correctly and feed it climate model simulation data. 

The idea of WPS processes is to remove as many technical and computational obstacles as possible 

 




be able to estimate the areas that will become  

someone could feed climate model simulations into an algorithm computing whether climate conditions are adequate for vineyards. 

The birdhouse project makes use of WPS to wrap climate service inside a WPS layer. 




## Where are the new developments
* ESGF efforts to offer services along with data
* EO Datacubes by remote data providers
* Big data analytics by FANG
* Future climate services will probably have to integrate all this stuff 

## Challenges
* No one will be able to master all the tools required to deliver advanced climate services
* We need to develop a collaborative model that can leverage the specialized expertise of specialists around the world. 
* Climate services need to be grounded in user needs, so a "push" model doesn't work. People close to users need to be involved in the design of climate services. (cue co-x buzzwords)

## Our vision
* Use of standards to expose data and specialized services
* Interconnect multiple service providers through standards
* Abstract technical and scientific complexity
* Create a competitive/collaborative market for ideas, products and services, mixing the public and private sector. 

## Who we are (side-box)