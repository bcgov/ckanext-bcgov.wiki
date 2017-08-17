# !!! Work in Progress !!!
_I'm slamming my ideas down very quickly and roughly here._

***

| RoadMap descriptions |
| ----------- |
|[Upgrade BCGOV/CKAN based on CKAN 2.5.4 to CKAN 2.7](#upgrade-bcgovckan-based-on-ckan-254-to-ckan-27)|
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

| bubba |
| ----- |
|[UX/UI study of editors and data users -> update UI](#uxui-study-of-editors-and-data-users---update-ui)|
|[review existing extensions for utility and application to BCDC](#review-existing-extensions-for-utility-and-application-to-bcdc)|
|[include map layernames / business field names in catalogue](#include-map-layernames--business-field-names-in-catalogue)|
|[Back-office work - fix bugs, use scheming, high availability](#back-office-work----adopt-new-version-fix-bugs-use-scheming-high-availability)|
|[Build integrated services for operational intelligence collection and presentation](#build-integrated-services-for-operational-intelligence-collection-and-presentation)|
|[implement support for BCEID and 3rd party authentication](#implement-support-for-bceid-and-3rd-party-authentication)|
|[Implement subject categories and drop sector classification](#implement-subject-categories-and-drop-sector-classification)|
|[Setup DCAT service to simplify interoperation with other catalogues - like Canada](#setup-dcat-service-to-simplify-interoperation-with-other-catalogues---like-canada)|
|[Remove unused Disqus extension](#remove-unused-disqus-extension)|
|[Add Schema.org classification - to improve findability](#add-schemaorg-classification---to-improve-findability)|


# Upgrade BCGOV/CKAN based on CKAN 2.5.4 to CKAN 2.7

This is "in progress".  
The questions was do we rebase on 2.7 or do we apply updates/patches to our 2.5.4 fork.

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

## Interoperability with Authentication Services
Integrate with
* BCEID
* 3rd party authentication services such as Facebook, Google, AWS IAM, Twitter, GitHub, Instagram.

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

# UX/UI study of editors and data users -> update UI 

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

# review existing extensions for utility and application to BCDC

This can be done as an in-house exercise.  
* create a script for people to follow
* standardize the method of collection - past into a shared spread sheet?  some method of compiling the results.

# Include map layernames / business field names in catalogue  

The integration between MPCM, BCGW, DWDS, AGOL and application can benefit from this.
More detail needed here.

# Back-office work  - adopt new version, fix bugs, use scheming, high availability

more detail needed.

# Build integrated services for operational intelligence collection and presentation

more detail needed.

# implement support for BCEID and 3rd party authentication

more detail needed.

# Implement subject categories and drop sector classification

more detail needed.

# Setup DCAT service to simplify interoperation with other catalogues - like Canada

more detail needed.

# Remove unused Disqus extension

more detail needed.

# Add Schema.org classification - to improve findability

more detail needed.