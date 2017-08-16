# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/en/1.0.0/)
and this project adheres to [Semantic Versioning](http://semver.org/spec/v2.0.0.html).

## [Unreleased](Unreleased)

## [1.6.6](1.6.6) - 2017-08-16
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
