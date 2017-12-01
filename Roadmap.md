***

# _DRAFT_

***

| RoadMap descriptions |
| ----------- |
|[Upgrade BCGOV/CKAN (based on 2.5.4) to the latest stable release (2.7)](#upgrade-bcgovckan-based-on-254-to-the-latest-stable-release-27)|
|[Data Search Enhancements and Find-ability enhancements](#data-search-enhancements-and-find-ability-enhancements)|
|[Metadata Schema modifications](#metadata-schema-modifications)|
|[Metadata Record and resource view enhancements](#metadata-record-and-resource-view-enhancements)|
|[Data Currency and Activeness Tooling](#data-currency-and-activeness-tooling)|
|[Interoperability Enhancements](#interoperability-enhancements)|
|[* Interoperability with other Catalogues](#interoperability-with-other-catalogues)|
|[* Interoperability with Authentication Services](#interoperability-with-authentication-services)|
|[* Integration improvements with internal Data BC Service](#itegration-improvements-with-internal-data-bc-services)|
|[Editor Tools Enhancements](#editor-tools-enhancements)|
|[Dataset Download Enhancements](#dataset-download-enhancements)|
|[Commenting System Replacement](#commenting-system-replacement)|
|[UX/UI study of editors and data users](#uxui-study-of-editors-and-data-users)|
|[Perform an environmental review of existing extensions for utility and application to BCDC](#perform-an-environmental-review-of-existing-extensions-for-utility-and-application-to-bcdc)|
|[Include map layernames / business field names in catalogue](#include-map-layernames--business-field-names-in-catalogue)|
|[Position the Catalogue for high availability and Cloud readiness](#position-the-catalogue-for-high-availability-and-cloud-readiness)|
|[Build integrated services for operational intelligence collection and presentation](#build-integrated-services-for-operational-intelligence-collection-and-presentation)|
|[Implement subject categories and drop sector classification](#implement-subject-categories-and-drop-sector-classification)|
|[Add Schema.org classification - to improve find-ability](#add-schemaorg-classification---to-improve-find-ability)|
|[Create a single map preview for geographic records](##create-a-single-map-preview-for-geographic-records)|



# Upgrade [BCGOV/CKAN](https://github.com/bcgov/ckan) (based on 2.5.4) to the latest stable release (2.7)

This is "in progress".  
Q/ The questions was do we rebase on 2.7 or do we apply updates/patches to our 2.5.4 fork.  
A/ We chose to proceed with the Rebase.

* This complete - Ready for testing by 
* Rebase is complete.
* CAD is now online
* It's deployed to OpenShift


# Data Search Enhancements and Find-ability enhancements

### The search feature can be improved.
* additions to search facets
* _Did you mean_ (DYM) and _People interested in this data set were also interested in..._ features.
* present a report to custodians "your data was found by people using (_this list of terms_ )"
* other improvements

### Find-ability can be improved also.
* Solr, the underlying search engine, can be configured with loglevel `INFO`.  With this log level every query is logged with metrics such as, response time, number of documents examined, number of successful hist.  It is a standard practice to collect this information for analysis.  With this information we can _"learn what people are finding"_  and more importantly _"what they are not finding"_ (which queries Zero results)
* Tooling to collect, and analyzed query metrics can be used to improve find-ability.
  * It can be used to inform custodians on what terms were used to find their data
  * with analysis we can learn common terms that miss, determine what they should correspond to, add these as aliases 
and keywords to improve find-ability.
  * with analysis we can tune queries: boost values of certain components of the query to return better quality results 

### [ckanext-discovery](https://github.com/stadt-karlsruhe/ckanext-discovery) may be a good candidate to add to our installation.
This extension provides multiple plugins that make it easier for your users to discover your data:

* [search_suggestions](https://github.com/stadt-karlsruhe/ckanext-discovery#search-suggestions): Provides real-time search suggestions in a drop-down box
* [similar_datasets](https://github.com/stadt-karlsruhe/ckanext-discovery#similar-datasets): Adds a list of similar datasets to the dataset detail view
* [solr_query_config](https://github.com/stadt-karlsruhe/ckanext-discovery#solr-query-config): Allows you to easily override the parameters that CKAN passes to Solr
* [tag_cloud](https://github.com/stadt-karlsruhe/ckanext-discovery#tag-cloud): Replaces the list of frequent tags on the home page with a tag cloud that shows the most popular tags scaled according to their popularity

# Metadata Schema modifications

* Implement [Table Schema](http://specs.frictionlessdata.io/table-schema/) and field search.
* Implement [ckanext-scheming](https://github.com/ckan/ckanext-scheming)
more detail needed.

# Metadata Record and resource view enhancements

Improvement of UI/UX on Metadata Record View and Resource View.
* additions of links to external services (WMS, etc.),
* specific resource information for specific types of resources,
* removal or de-emphasis of some presented information

# Data Currency and Activeness Tooling

Design and build integrated services which collect and present operational intelligence on data currency and activeness.
Work with infrastructure / DA on a service to log and share data currency and update info via the catalogue

This is potential large.  many system write logs.  I have an idea:
* collect logs, unstructured time series data, 
* transform it into structured data (with Logstash or some other tool),
* load it into some nosql system - i'm thinking ElasticSearch
* create visualization with Elk.

I'm not attached to what stack we use.  I see a gap.  We need to be better informed of our systems, how they perform, when they fall over or hickup.

# Interoperability Enhancements

## Interoperability with other Catalogues

Implement DCAT and ISO19139 with a successful pilot implementation with another Canadian catalogue (e.g. Government of Canada or City of Surrey) 

#### Data Catalog Vocabulary - (DCAT) - https://www.w3.org/TR/vocab-dcat/
> DCAT is an RDF vocabulary designed to facilitate interoperability between data catalogs published on the Web. [This document](https://www.w3.org/TR/vocab-dcat/) defines the schema and provides examples for its use.

> By using DCAT to describe datasets in data catalogs, publishers increase discoverability and enable applications easily to consume metadata from multiple catalogs. It further enables decentralized publishing of catalogs and facilitates federated dataset search across sites. Aggregated DCAT metadata can serve as a manifest file to facilitate digital preservation.

#### Resource Description Framework - (RDF) - https://www.w3.org/RDF/

> RDF is a standard model for data interchange on the Web. RDF has features that facilitate data merging even if the underlying schemas differ, and it specifically supports the evolution of schemas over time without requiring all the data consumers to be changed.

## Interoperability with Authentication Services
Integrate with
* BCEID
* 3rd party authentication services such as Facebook, Google, AWS IAM, Twitter, GitHub, Instagram.

The motivation for this is to allow other users to access and contribute data.  Potentially municipalities could add data to the catalogue if their users could be authenticated.

## Integration improvements with internal Data BC Service
* SDE, 
* ArcMap, 
* iMapBC (a layer visualization tool developed by the Ministry), 
* Hectares BC (a Web-accessible geographic analysis tool developed by the Ministry), 
* DataBC Mashup Framework (a dataset combination and Web mapping tool developed by the Ministry), 
* the BC Geographic Warehouse (an Oracle repository of BC Government spatial datasets), 
* and provisioning of CSW.

# Editor Tools Enhancements
Authoring (Metadata Management) enhancements:
* addition of validation,
* auto-completion, and 
* UI/UX improvements

# Dataset Download Enhancements

The previous Download Service called the Data Warehouse Download Service (DWDS) was a distinct system from the Catalogue.
The interface and user experience was too jarring: 
* users would be abruptly be taken to another drastically different application 
* the use had already clicked the `download` link yet they were taken to an application where they needed to "press a bunch of buttons" further, in order to download what they want.

There is a project in progress to replace the DWDS interface.
DWDS now has an API.

There are two tools available to replace the old DWDS interface.
* Modal Order Widget (MOW), also called the Order Fulfillment Interface (OFI)
* Persistent Order Widget (POW)

* The MOW is called from the catalogue.  The catalogue metadata records contain Object Names and not Layer Names.
* The MOW/OFI uses Object Names to initiate order through the DWDS API.
* The POW us called from iMap.  iMap works with Layers fundamentally, and passes layer ids to the POW.
* the POW uses Layer Names/IDs to determine the underlying data requested for the order.

We are currently working to unify the order experience using the POW though there is a current challenge outlined above.

# Commenting System Replacement
Remove unused Disqus extension

more detail needed.

# UX/UI study of editors and data users 

We need to perform an assessment of the user experience.
I hypothesize that we have 4 groups of users:
* new editors 
* experience editors
* experienced users of the catalogue - people looking for, finding, and using data
* inexperienced users
### some brain storming:
* somehow to some user testing with-in the catalogue 101
* Hackathons - be prepared and gather info when our data is being used.
* solicit is from users - reach out - gather a list of recently logged in users, contact them, call them.

# Perform an environmental review of existing extensions for utility and application to BCDC

This can be done as an in-house exercise.  
* create a script for people to follow
* standardize the method of collection - past into a shared spread sheet?  some method of compiling the results.

# Include map layernames / business field names in catalogue  

The integration between MPCM, BCGW, DWDS, AGOL and application can benefit from this.
More detail needed here.

# Position the Catalogue for high availability and Cloud readiness

more detail needed.

# Build integrated services for operational intelligence collection and presentation

more detail needed.

# Implement subject categories and drop sector classification

There is an existing ticket for this [#153](https://github.com/bcgov/ckanext-bcgov/issues/153)

From the Canadian federal government's taxonomy [site](http://www.thesaurus.gc.ca/default.asp?lang=En&n=EAEAD1E6-1)  the 19 subjects are:
- AA Arts, Music, Literature
- AG Agriculture
- EC Economics and Industry
- ET Education and Training
- FM Form descriptors
- GV Government and Politics
- HE Health and Safety
- HI History and Archaeology
- IN Information and Communications
- LB Labour
- LN Language and Linguistics
- LW Law
- MI Military
- NE Nature and Environment
- PE Persons
- PR Processes
- SO Society and Culture
- ST Science and Technology
- TR Transport

These are implemented in the federal [Open Government Portal](http://open.canada.ca/data/en/dataset).

Alberta's open data [portal](https://open.alberta.ca/dataset?_topic_limit=0) has 29 'Topics' instead of Subjects - and they do not match the federal 'Subjects'.

BCGOV web content taxonomy - has 15 subjects - was based on the Canadian federal subjects -  excludes some (Form Descriptors, Military, Persons) and combines others (Arts and History):
- Agriculture
- Arts and History
- Economics and Industry
- Education and Training
- Government and Politics
- Health and Safety
- Information and Communications
- Labour
- Languages
- Law and Legislation
- Nature and Environment
- Processes
- Science and Technology
- Society and Culture
- Transport

While it may be beneficial to apply BCGov web content subject categories to digital resources for various reasons - and replace Sectors - more investigation of how cross jurisdictional -federated search with Canada and the other provinces would work is necessary. One simple fix would be to apply duplicate GovCanada subjects  where a BCGov combination subject is present.

## Catalogue Story
- Metadata records are group into Sectors.  
- We want to use Subject categories instead - the same subject categories as used by the Federal government.
- There is an existing ticket for this: [#153](https://github.com/bcgov/ckanext-bcgov/issues/153)
- And it is in our project roadmap: [Implement subject categories and drop sector classification](#implement-subject-categories-and-drop-sector-classification)

### Impact to the Catalogue
- This may be a barrier to federating with the Government of Canada Catalogue.
- Other?

## Data warehouse, BCGW Story
- DataBC evolved from GeoBC.  
- Data in the BCGW was initially classified from a GeoBC (Dirty ministries) perspective (Do I have that right?).
- The classification hierarchy is documented here:  http://apps.bcgov/standards/dbc/Data_Classification_Hierarchy
- As DataBC we now have to categorize data that is outside of the original classification categories (Subjects have been added to _ad hoc_)
- We are encountering issues with the existing classification system in the BCGW.

### Impact to BCGW:
- How do we categorized data that is outside the current category classification?
- iMap – the current categories are used in the layer picker (which you add a layer)
- ArcMap – the layer library also uses the current categories.
- MPCM – _is there an impact?_
- Old Distribution interface – Melinda pointed out where this is in the old distribution interface.
- KML?
- WMS?
- Other?

# Add Schema.org classification - to improve find-ability

From Schema.org
> Schema.org provides a collection of shared vocabularies webmasters can use to mark up their pages in ways that can be understood by the major search engines: Google, Microsoft, Yandex and Yahoo!

http://schema.org/
> Schema.org is a collaborative, community activity with a mission to create, maintain, and promote schemas for structured data on the Internet, on web pages, in email messages, and beyond.

From: http://schema.org/docs/faq.html
#### Q: What is the purpose of schema.org?
> Schema.org is a joint effort, in the spirit of sitemaps.org, to improve the web by creating a structured data markup schema supported by major search engines. On-page markup helps search engines understand the information on web pages and provide richer search results. A shared markup vocabulary makes easier for webmasters to decide on a markup schema and get the maximum benefit for their efforts. Search engines want to make it easier for people to find relevant information on the web. Markup can also enable new tools and applications that make use of the structure.

# Create a single map preview for geographic records
- we have several map previews for geographic records, which use various map background and don't have legends. We should have one single preview for geographic records

more detail needed.