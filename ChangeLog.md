# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/en/1.0.0/)
and this project adheres to [Semantic Versioning](http://semver.org/spec/v2.0.0.html).

***

| Table Of Contents |
| ----------------- |
|[Unreleased](#unreleased)|
|[Released](#released)|

***

## Unreleased

***

## 1.7.0 - 2017-10-??
### To Be Added
- _Implement Scheming extension [ckanext-scheming](https://github.com/ckan/ckanext-scheming) : Investigating_
- _Rebase [bcgov/ckan](https://github.com/bcgov/ckan) based on [ckan/ckan](https://github.com/ckan/ckan) 2.5.4 to 2.7 : In progress_
### To Be Fixed
- Reference to bootstrap CSS resource from OpenLayers resolves correctly. (moved from 1.6.6)

***
## Released
***

[Release Tag Ledger](https://github.com/bcgov/ckanext-bcgov/releases)

***
## 1.6.6 - 2017-09-28
### Changed
- OFI orders for entire province no longer send a bounding box.
- Upgraded to latest patch of CKAN - now on v2.5.5

### Fixed
- `organization_list_related` correctly parses `organizations` parameter.
- inconsistencies and problems with `recline_map_view` resolved with cache flush and correct revision of leaflet.
- Reference to bootstrap CSS resource from OpenLayers resolves correctly. (FAIL) moved to 1.7
- StatsTrack failures resolved : `ckanext-ga-report` using a deprecated metric from google analytics.
- API console fixed for remote resources

### Removed
- Turn of KML preview for resources.
- Remove the URL link on Geographic Record Resources

## 1.6.5 - 2017-06-12
### Fixed
- MarkDown syntax works in `Data Quality`, `Lineage`, and `Purpose` fields
### Changed
- Geographic Metadata Records creation interfaces general cleanup.
- Geographic Metadata Records creation streamlined
-- draft records can be saved without adding a resource.
-- draft records are view able to all branch editors
-- links to the Order Fulfillment Interface (OFI) for each resouce type is now a button click.

## 1.6.4 - 2017-0?-??
### Added
- implement integrated Geographic data extraction into UI - OFI
- implement Swagger based Console for API experimentation 
- create dashboard to show organizations an editor has access to

## 1.6.3 - 2017-03-21
### Fixed
- recline map background 
- problems with OFI record creation and deletion

## 1.5.3 - 2016-11-03
### Fixed
- resolve issue with Google Analytics recording
- resolve issue with mult-language availability - remove to prevent indexing by bots
- resolve unable to add new organizations
- resolve issue with editors removed from an organization continuing to receive email

### Changed
- minor change to UI for lineage and purpose 
- modify ini to support grid_view resource_view

### Removed
- remove not used fields in apps and webservice schema

## 1.5.1 - 2016-09-20
### Added
- include information on date of update and filesize for filestore resources

### Changed
- determine if issues with DataPusher/DataStore and latency remain
- determine if timing of organization views and record updates remain for editors
- investigate potential to merge record schema / use scheming

## 1.4.0 - 2016-08-13
### Changed
- upgrade to CKAN 2.5.2 

### Fixed
- confirm functions of OFI API will work for DWDS interface

## 1.3.1 - 2016-02-14
### Fixed
- hotfix to deal with MapQuest maptiles change in service

## 1.3.0 - 2016-07-12
### Changed
- implement 2.3.4
- update page header/footer

### Fixed
- fix Google Analytics

### Removed
- purge ghost users
- investigate timing associated with less privileged roles

## 1.0.6 - 201?-??-??
### Added
- added a permalink feature at the top of each package to easily reference the immutable Unique Identifier.

### Changed
- made the data lineage field visible.

### Removed
- removed the redundant Database ObjectName field from the Additional Information section.
- removed the ISO standard classification tag from the tabular dataset package types.

## 0.0 - 2015-01-01
### Added
- All the metadata previously found in the Geographic Data Discovery Service is now in the B.C. Data Catalogue.

### Removed
- Retired the Geographic Data Discovery Service. 