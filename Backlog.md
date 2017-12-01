# ToDo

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
