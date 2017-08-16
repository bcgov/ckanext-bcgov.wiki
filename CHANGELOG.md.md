# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/en/1.0.0/)
and this project adheres to [Semantic Versioning](http://semver.org/spec/v2.0.0.html).

## Unreleased

## 1.6.6 - 2017-08-16
### Changed
- OFI orders for entire province no longer send a bounding box.
- Upgraded to latest patch of CKAN

### Fixed
- `organization_list_related` correctly parses `organizations` parameter.
- inconsistencies and problems with `recline_map_view` resolved with cache flush and correct revision of leaflet.
- Reference to bootstrap CSS resource from OpenLayers resolves correctly. 
- StatsTrack failures resolved : `ckanext-ga-report` using a deprecated metric from google analytics.
- API console fixed for remote resources

### Removed
- Turn of KML preview for resources.
- Remove the URL link on Geographic Record Resources

## 1.6.5 - 2017-08-16
### Fixed
- MarkDown syntax works in `Data Quality`, `Lineage`, and `Purpose` fields
### Changed
- Geographic Metadata Records creation interfaces general cleanup.
- Geographic Metadata Records creation streamlined
-- draft records can be saved without adding a resource.
-- draft records are view able to all branch editors
-- links to the Order Fulfillment Interface (OFI) for each resouce type is now a button click.

## 1.6.4 - 2017-08-16
### Changed
- implement integrated Geographic data extraction into UI - OFI
- implement Swagger based Console for API experimentation 
- create dashboard to show organizations an editor has access to
## 1.6.3 - 2017-08-16
- fixed recline map background 
- fixed problems with OFI record creation and deletion
## 1.5.3 - 2017-08016
- resolve issue with Google Analytics recording
- resolve issue with mult-language availability - remove to prevent indexing by bots
- minor change to UI for lineage and purpose 
- remove not used fields in apps and webservice schema
- resolve unable to add new organizations
- modify ini to support grid_view resource_view
- resolve issue with editors removed from an organization continuing to receive email

#### 1.5
- include information on date of update and filesize for filestore resources
- determine if issues with DataPusher/DataStore and latency remain
- determine if timing of organization views and record updates remain for editors
- investigate potential to merge record schema / use scheming

#### 1.4
- confirm functions of OFI API will work for DWDS interface
- upgrade to CKAN 2.5.2 

#### 1.3.1:
- hotfix to deal with MapQuest maptiles change in service

#### 1.3:
- implement 2.3.4
- update page header/footer
- fix Google Analytics
- investigate timing associated with less privileged roles
- purge ghost users

#### 1.06:
- added a permalink feature at the top of each package to easily reference the immutable Unique Identifier.
- made the data lineage field visible.
- removed the redundant Database ObjectName field from the Additional Information section.
- removed the ISO standard classification tag from the tabular dataset package types.

## Versions / Milestones
January 1, 2015
- Retired the Geographic Data Discovery Service. All the metadata previously found in that service is now in the B.C. Data Catalogue.