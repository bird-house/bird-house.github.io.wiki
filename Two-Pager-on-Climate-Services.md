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

As the need for climate change adaptation becomes more urgent, countries are increasingly setting up climate service centres. These organisations usually include climate scientists, sector experts or liaison agents and a core team of climate services specialists or facilitators. Climate services are usually created by feeding future climate scenarios into impact models that describe sector specific impacts. A typical example is an hydropower producer wanting to know whether more or less water will flow into its reservoirs and how this will affect electricity generation. In this case, future climate scenarios generated by climate models would feed into an energy model calibrated on past observations. Climate services are thus an hybrid creature made of historical and future climate information feeding into sector specific models. 

The challenge these climate service specialists face amounts to condensing huge volumes of scientific data into graphics that are easy to understand by a layperson. Already, the data generated by all the climate models is too big to be hosted by a single modeling centre and is distributed over the world. With the next generation of models, and the next wave of satellites imaging the entire world every day, climate services are turning into a big data problem. Furthermore, 




s the number of climate model

The dual challenge of including as much scientific  information as possible while also delivering products that are simple to understand makes climate services an aggregation exercise: how to  





As such, they cannot be created in an ivory tower by climatologists alone. Rather, they're usually the outcome of often long and arduous conversations between 

As such, the people creating climate services are not  

The people producing and delivering climate services usually have training in climatology and another discipline. 

This information can be used to understand the potential impacts of greenhouse gases and aerosols, and ultimately support 


Climate services can be defined as the "user-driven provision, translation and transformation of climate knowledge and information to enhance users’ understanding of climate change and its impacts, in support of adaptation decision-making and planning" [NRCan CSWG]. Climate services usually look at time scales of the order of 10 to 100 years, and are thus considered distinct from weather predictions, which focus on the next two weeks. 


This artificial boundary is however being muddied by seasonal and decadal predictions, 

 

Forward looking national met offices typically provide baseline climate services, while research institutions, NGOs and the private sector cater to more specialized needs. In all cases, the process usually involves crunching large volumes of observed and simulated data to 

Such services are typically offered by national met offices, non-profits, academics or the private sector. 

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