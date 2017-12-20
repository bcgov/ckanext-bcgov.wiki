***

# _DRAFT_

***
_The following table is an effort to group the work by driving motivations_

| Driving Objectives | Description |
| ------------------ | ----------- |
| Federation | The intention is to _federate_ with CKAN catalogues of the municipality of Surrey, the province of Alberta and The Federal Government.<br>More details: [Federation](#federation)<br>This is motivating the following:<br><ul><li>[Upgrade BCGOV/CKAN (based on 2.5.4) to the latest stable release (2.7)](#upgrade-bcgovckan-based-on-254-to-the-latest-stable-release-27)</li><li>[Integration of ckanext-scheming](#integration-of-ckanext-scheming)</li><li>[Integration of ckanext-dcat](#itegration-of-ckanext-dcat)</li><li>[Implement subject categories and drop sector classification](#implement-subject-categories-and-drop-sector-classification)</li></ul>|
| UI/UX Enhancements | This is a broad objective.  The objective is to look at what our peers are doing, identify what we like and implement it.  This is yet to be fully defined however there are specific bug fixes and low hanging fruit that can be done. <br><ul><li>[Integrate Persistent Order Widget](#integrate-persistent-order-widget-pow)</li><li>[Assess State of Disqus Integration](#assess-state-of-disqus-integration)</li><li>[Create a single map preview for geographic records](#create-a-single-map-preview-for-geographic-records)</li></ul>|
| Find-ability through search engines | This is adoption of best practices as described on [Schema.org](https://schema.org).<br> > Annotating our pages following recommendations from schema.org will make our metadata more meaningful to search engines and will enhance findability through search engines such as [google.com](google.com), [Bing](bing.com) <br><ul><li>[Add Schema.org classification - to improve find-ability](#add-schemaorg-classification---to-improve-find-ability)</li><li>[Integration of ckanext-dcat](#itegration-of-ckanext-dcat) This is not just for Federation.</li></ul>|
| NRS Driven Enhancements |<br><ul><li>[Upgrade BCGOV/CKAN (based on 2.5.4) to the latest stable release (2.7)](#upgrade-bcgovckan-based-on-254-to-the-latest-stable-release-27) - required to utilized community bug fixes</li><li>[Integration of ckanext-scheming](#integration-of-ckanext-scheming) - required to add new metadata fields</li><li>[Integration of Friction-less Data](#integration-of-friction-less-data) - required for their data annotation needs.</li></ul> |

***

| Table Of Contents - RoadMap descriptions |
| ----------- |
|[Upgrade BCGOV/CKAN (based on 2.5.4) to the latest stable release (2.7)](#upgrade-bcgovckan-based-on-254-to-the-latest-stable-release-27)|
|[Integration of ckanext-scheming](#integration-of-ckanext-scheming)|
|[Integration of Friction-less Data](#integration-of-friction-less-data)|
|[Federation](#federation)|
|[Integration of ckanext-dcat](#itegration-of-ckanext-dcat)|
|[Integrate Persistent Order Widget](#integrate-persistent-order-widget-pow)|
|[Assess State of Disqus Integration](#assess-state-of-disqus-integration)|
|[Implement subject categories and drop sector classification](#implement-subject-categories-and-drop-sector-classification)|
|[Add Schema.org classification - to improve find-ability](#add-schemaorg-classification---to-improve-find-ability)|
|[Create a single map preview for geographic records](#create-a-single-map-preview-for-geographic-records)|

| Completed | Description |
| --------- | ----------- |
|[Audit CKAN implementations and their adoption of Extensions](#audit-ckan-implementations-and-their-adoption-of-extensions)|

****
# Upgrade [BCGOV/CKAN](https://github.com/bcgov/ckan) (based on 2.5.4) to the latest stable release (2.7)

| Questions/Unknowns | Answers |
| ---- | ---- |
| What precisely is the problem with the OFI service?| apps.gov.bc.ca is no a public domain.  There is a call made from the CKAN service to that subdomain.  Because DLV is in OpenShift it is not able to resolve the name or the network.<br>Leo suggested the call to determine privs should be made from the client (web browser) not the back-end server.<br> this further precipitates the need to implement the POW|
|Is OpenShift Production Ready? |No.  We will have DLV in OpenShift. TEST and PROD will remain where they are.  Operating DLV in OpenShift grants Highway3 and the catalogue team more visibilty into the DLV operating environment.|
| What is the timeline for the upgrade being completed in PROD?| We've decided to push the upgrade into TEST (Dec 19, 2017). Mat is working right now on creating a ticket.|
|Is there documentation that describes the configuration?||

| Technical work unit | description |
| ------------- | -------- |
|  | |

|Deliverables | 
| ------ |
| |

This is "in progress".  
**Q:** The questions was do we rebase on 2.7 or do we apply updates/patches to our 2.5.4 fork.  
**A:** We chose to proceed with the Rebase.

* This _complete_ - Ready for testing by the catalogue team
 * Rebase is complete.
 * CAD is now online
 * It's deployed to OpenShift

---

# Integration of [ckanext-scheming](https://github.com/ckan/ckanext-scheming)

| Questions/Unknowns | Answers |
| ---- | ---- |
|**Question raised by Greg:**<br><ul><li>our current system has many assertions built into the form submissions.  This was quite a big deal</li><br><li>Does scheming have facilities that satisfy our form validation/assertion needs?</li></ul> | Still to be verified but in my reading it appears that assertions are a capability of Scheming|

| Technical work unit | description |
| ------------- | -------- |
| ckanext-scheming integration | |
| ckanext-combination integration| |
| ckanext-repeating integration| |

|Deliverables | 
| ------ |
| |

* This will add the ability to modify our schema through configuration rather than a modeling and development exercise.
* This will allow us to add metadata elements to satisfy requirements for Federation, and For the `NRS` schema requests.
* This will allow us to share our schema more easily.

*Status:* Status: converting the current scheming for dataset to use this extension.


# Integration of [Friction-less Data](https://frictionlessdata.io)

| Questions/Unknowns | Answers |
| ---- | ---- |
| What extensions or integrations exist for CKAN?| |
| What are other CKAN installations doing?| |

| Technical work unit | description |
| ------------- | -------- |
|  | |

|Deliverables | 
| ------ |
| |

Frictionless Data shortens the path from data to insight with a collection of specifications and software for the publication, transport, and consumption of data.
More detail needed here.

> Have you ever been given a CSV and wanted to load it into a DB Table so that you can do queries, visualizations or otherwise analyze it?
> 
> You get a CSV:
> * it may have some title information, 
> * maybe a blank line, 
> * maybe some headers, 
> * some headers could be missing, 
> * finally you have the data.
>  
> Looking at the Data:
> * the data could have blank lines,
> * empty values,
> * garbage,
> * characters in strange encodings.
> 
> To load this file into a DB table you have to 
> * look into the `CSV` and guess at what each column’s type is
> * guess the columns purpose
> * guess the allowed values
> * guess character encoding the file has 
> 
> For `CSV`s containing Geospatial data you have to: 
> * guess what order lat/log or long/lat, 
> * coordinate system, 
> * projection, 
> * time stamp format etc.
>  
> **Frictionlessdata proposes:** 
> * every CSV has an accompanying `datapackage.json`
> * This is a manifest in a standard, machine readable format (`JSON`). 
> * It uses standardized Schema and type taxonomy. 
> * It describes every aspect of the accompanying data file.
> * It can describe foreign key relationships to other files.
>  
> Together, the `datapackage.json` and the `datafile` are usable by tools that provide transformation, validation, and comprehension.
>  
> This is about enhancing the usability of data by providing a `datapackage.json` file.  This file contains type mapping for fields and other properties.
> This, and a number of tools around frictionless "level up" tabular data & Geospatial:  with the tools data can be easily transformed, verified and more.  Data becomes more usable.
> The AMBER project has a requirement for columns that contain identity information: These will be classified using frictionless.  This is so that Identity data will be separated.
> This is also a requirement driven by NRS's needs.
> Also, with this, data can be linked across datasets.  These are possible with Frictionless.


# Federation

| Questions/Unknowns | answers |
| ---- | ---- |
|Is federation a simple matter of running a harvester?|No.  If we were to harvest other catalogue's metadata, their schema must be the same as ours.|
| Who are the contacts in each jurisdiction? | Ian Ward for the feds (BoxKite guy?) |
| Does the Federal government have any documented guidelines on federation? | |
| What requirements does each jurisdiction have in order to federate with us? | |
| What is their definition of federations? will they harvest us? | |
| If they harvest us, what are all the technical issues? | Frequency, load, |
| do they require identical metadata schema? | |
| Do they require identical taxonomy?  (Subject/Sector)| |
| Do they require all metadata be available in both official languages?| |

| Technical work unit | description |
| ------------- | -------- |
|  | |

|Deliverables | 
| ------ |
| |

From my discussion with Greg Lawrance:  
**Q:** Is federation a simple matter of running a harvester?  
**A:** No.  If we were to harvest other catalogue's metadata, their schema must be the same as ours.  
> Greg questioned the value of collecting other catalogue's metadata.
> Google is the _de facto_ search engine that everyone uses. It is ubiquitous.  We don't want to reinvent/reproduce what they already do.
> Harvesting other catalogues is only one side of the federation equation: Say the feds want to federate with us, again our catalogue would need to have the same metadata fields as theirs.
>   It is an objective of the federal government to federate.  If someone searches their catalogue and they find “bear habitat” data that comes from our (BC) catalogue, They would be very happy.
> I asked Greg if we have contacts or how to go about it.
> **Yes**, reach out to someone and ask them what their plan is, how close they are to it, what they need from us, etc.  
> Greg reminded me that our catalogue is in English – **Do the feds have a plan for translation?**
> Greg mentioned some names: Ian Ward for the feds (BoxKite guy?)   Greg assured me that Ian is sharp (my word).  If they were to harvest our data they would do it wisely.  
> They would not hammer us bringing us down – Ian is sharp – we should consider this.
> Greg brought up some risks:
> * What interval to they intend to perform harvesting?  
> * If they do it only once a year that would not work: their data would be stale.
> Greg had other names for Surrey and Alberta … my memory is not good on this…I could be making this up.  Elaine I did get your email stating you have contacts.
> **In short reaching out to people in each jurisdiction is the way to start.**
### Making the DataBC Catalogue federation capable with the Federal Government:
#### Adoption Subjects following the Federatl Government's standard.
> I realized something and Greg confirmed it: the current **Sectors** have nothing to do with the structure of data in the BCGW, the Layer Library, the Layer Picker, etc.
> We can change from **Sectors** to **Subjects** freely.
#### Our Sector Classification is a barrier to the Federal Government's object of Federating with us [verify]
#### Adding missing metadata fields
> * Greg described **a long thorough exercise we went through to arrive at our defined schemas**.  We’ve identified the minimum useful set of metadata fields.
> * A big consideration is to not overwhelm editors with reams and reams of fields to input.  This brings up the UI/UX for editors.  Can we do a better job?
#### the ckanext-scheming extension make modifying our schema a configuration exercise not a analysis and code change exercise.


## Itegration of [ckanext-dcat](https://github.com/ckan/ckanext-dcat)

| Questions/Unknowns | Answers |
| ---- | ---- |
| Is this simply a matter of adding `ckanext-dcat`?| |
| what does this extension provide? | it adds endpoint that server RDF/XML, Turtle, N-Triples, and JSON-LD. see [ckanext-dcat#dataset-endpoints](https://github.com/ckan/ckanext-dcat#dataset-endpoints)|
| Why do this?| the ckanext-dcat extension will position the catalogue to be federation-capable.  At the same time, it will improve the quality of search results in google, and other search engines.  This is because describing our content with RDF/DCAT is a recommendation of Schema.org.| 

| Technical work unit | description |
| ------------- | -------- |
|  | |

|Deliverables | 
| ------ |
| |

> Implement DCAT and ISO19139 with a successful pilot implementation with another Canadian catalogue (e.g. Government of Canada or City of Surrey) 

#### Data Catalog Vocabulary - (DCAT) - https://www.w3.org/TR/vocab-dcat/
> DCAT is an RDF vocabulary designed to facilitate interoperability between data catalogs published on the Web. [This document](https://www.w3.org/TR/vocab-dcat/) defines the schema and provides examples for its use.

> By using DCAT to describe datasets in data catalogs, publishers increase discoverability and enable applications easily to consume metadata from multiple catalogs. It further enables decentralized publishing of catalogs and facilitates federated dataset search across sites. Aggregated DCAT metadata can serve as a manifest file to facilitate digital preservation.

#### Resource Description Framework - (RDF) - https://www.w3.org/RDF/

> RDF is a standard model for data interchange on the Web. RDF has features that facilitate data merging even if the underlying schemas differ, and it specifically supports the evolution of schemas over time without requiring all the data consumers to be changed.

# Integrate Persistent Order Widget (POW)

| Questions/Unknowns | Answers |
| ---- | ---- |
| | |

| Technical work unit | description |
| ------------- | -------- |
|  | |

|Deliverables | 
| ------ |
| |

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

# Assess state of Disqus integration

| Questions/Unknowns | Answers |
| ---- | ---- |
|Is our current Disqus installation broken or misconfigured?| After some analysis from jared, it was determined that it is out of date with the current API|
|Do we want to fixit/Keep it?| The feeling is no.  We are using a free tier and may be in violation of some license,  Using the payed tier would introduce other issues: Disqus serves up advertising. The license may not work with what we require|
|can we abandon the commenting system completely?| A requirement of Open Data, as defined by the previous government, is that the public must be able to comment on data.  There is no strict literal definition of how commenting capabilities be provided.  We could simply have a form or an email address|
|Are there other concerns about operating a commenting system in general?|Yes.  Moderation.  Do we have the capacity to moderate a commenting system?|
| Disqus is an official extension of CKAN.  Is it being abandoned?| |

| Technical work unit | description |
| ------------- | -------- |
|  | |

|Deliverables | 
| ------ |
| |

Assess:
* Is the ckanext-bcgov plugin for Disqus broken
* How much effort is it to fix it


> It's broken.  I'll venture a guess that it's simply a configuration issue or a small code change.
>
> I got admin access to the disqus moderation tools.  I see no outstanding comments.
> 
> I composed two comments: one as an anonymous user the other logged in with my idir.
> The comment submission process appears to work correctly.
> I saw no errors in the logs - though there are never errors in the PROD logs.  
> In fact I could not see any indication of any code path in the disqus extension being executed.
> I looked again at the admin console and found nothing.
> 
> I explored the code a bit and learned that the disqus plugin is part of ckanext-bcgov.
> I'm going to guess that it is simply misconfigured.



# Implement subject categories and drop sector classification

| Questions/Unknowns | Answers |
| ---- | ---- |
| | |

| Technical work unit | description |
| ------------- | -------- |
|  | |

|Deliverables | 
| ------ |
| |

**MORE DETAIL NEEDED**  
_Update: Dec 1_  
From a conversation with Greg Lawrance:  
> **How to Switch to Subjects:**  
> Get agreement between branch directors on what to set for their Subjects.  
> **Historical motivation:**  Ministries were mandated to publish data in sectors.  Sectors were added at the sub-organization (Division) level.  This didn’t work.  
> **Idea:** allow editors to set Subject at the metadata record level.

* Sectors are assigned at the Sub-organization level.
* current use of Sectors:  

| Sector | usage count |
| ------ | ----------- |
|Economy| 28|
|Education| 6|
|Finance| 7|
|Health and Safety| 16|
|Justice| 7|
|Natural Resources| 70|
|Service| 33|
|Social Services| 9|
|Transportation| 8|
* ISO-19115 Topics are mandatory for Geographic dataset resources.
* ISO-19115 topics:

| topic | count |
| ----- | ----- |
|biota| 764|
|boundaries| 652|
|planningCadastre| 292|
|environment| 282|
|economy| 244|
|imageryBaseMapsEarthCover| 191|
|geoscientificInformation| 166|
|inlandWaters| 159|
|society| 102|
|location| 70|
|transportation| 54|
|structure| 42),
|utilitiesCommuncation| 40|
|oceans| 18|
|climatologyMeteorologyAtmosphere| 16|
|health|12|
|elevation|6|
|farming|4|
|unknown| 1|

### Our Sector classification is a barrier to the Feds federating with us.

I learned that there are many more Subjects not listed in the list below.  These come for the [Government of Canada Core Subject Thesaurus](http://www.thesaurus.gc.ca/default.asp?lang=En&n=EAEAD1E6-1)

#### A _sketch_ of the change process:
* define the change:
  * will we remove Sectors at the sub-organization level.
  * will editors assign subjects at the metadata record level.
* contact editors and custodians informing them of the change.

#### A _sketch_ of the technical change:
* Sectors are part of the facet search
  * remove sectors from the facet search
  * remove sectors from the DB and code
* add Subjects to the DB and Code
  * adding this as another metadata element to metadata records.
* add Subjects as a facet and the UI.
* automate as much as possible the migration from Sectors to Subjects
  * Some subjects correspond with Sectors - we can set the subject for metadata records where they match
  * where there is no corresponding subject, contact editors/custodians soliciting what they wish.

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

## Catalogue Historical Context
- Metadata records are group into Sectors.  
- We want to use Subject categories instead - the same subject categories as used by the Federal government.
- There is an existing ticket for this: [#153](https://github.com/bcgov/ckanext-bcgov/issues/153)
- And it is in our project roadmap: [Implement subject categories and drop sector classification](#implement-subject-categories-and-drop-sector-classification)

### Impact to the Catalogue
- This may be a barrier to federating with the Government of Canada Catalogue.
- Other?

## Data warehouse, BCGW Context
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

| Questions/Unknowns | Answers |
| ---- | ---- |
| What specifically needs to be done?| My understanding is that we simply need to add ckanext-dcat and with that configure and define the serialization format we wish to support - I suggest we go with JSON-LD.  This is about improving search results.  There are tools and methods to test changes and measure success using SEO tools provided by google.|

| Technical work unit | description |
| ------------- | -------- |
|  | |

|Deliverables | 
| ------ |
| |

From Schema.org
> Schema.org provides a collection of shared vocabularies webmasters can use to mark up their pages in ways that can be understood by the major search engines: Google, Microsoft, Yandex and Yahoo!

http://schema.org/
> Schema.org is a collaborative, community activity with a mission to create, maintain, and promote schemas for structured data on the Internet, on web pages, in email messages, and beyond.

From: http://schema.org/docs/faq.html
#### Q: What is the purpose of schema.org?
> Schema.org is a joint effort, in the spirit of sitemaps.org, to improve the web by creating a structured data markup schema supported by major search engines. On-page markup helps search engines understand the information on web pages and provide richer search results. A shared markup vocabulary makes easier for webmasters to decide on a markup schema and get the maximum benefit for their efforts. Search engines want to make it easier for people to find relevant information on the web. Markup can also enable new tools and applications that make use of the structure.

# Create a single map preview for geographic records

| Questions/Unknowns | Answers |
| ---- | ---- |
| | |

| Technical work unit | description |
| ------------- | -------- |
|  | |

|Deliverables | 
| ------ |
| |

- we have several map previews for geographic records, which use various map background and don't have legends. We should have one single preview for geographic records

more detail needed.

****
**DONE**
# Audit CKAN implementations and their adoption of Extensions
Perform an environmental review of existing extensions for utility and application to BCDC
**DONE**
This can be done as an in-house exercise.  
* create a script for people to follow
* standardize the method of collection - past into a shared spread sheet?  some method of compiling the results.

