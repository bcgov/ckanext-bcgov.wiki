# B.C. Data Catalogue Roadmap & Development Wiki

With our move to 'open development' this wiki intends (it is draft) to describe the broad objectives and longer-term roadmap of development efforts for the [British Columbia Data Catalogue application](https://catalogue.data.gov.bc.ca/).  While individual issues are tracked in the relevant [CKAN core](https://github.com/CKAN) and BCGOV specific repos and assigned to specific release milestones this wiki provides a way to learn about higher-level objectives associated with each release and what is on the horizon.  This wiki also serves to document how we manage our repos and backlog - with respect to labeling, documenting releases, testing etc.

## Backlog Pipeline
Issues move through the following states:
  - New Issues - contains issues not assigned to a spring backlog
  - In Progress - work is assigned
  - Code Complete - code has been created however it may not be deployed
  - Review / QA - code is implemented in our test instance for quality assurance
  - Verify  - a final verification of the code Production can be made
  - Closed - ticket has been resolved and verification in production has been made


## Versions / Milestones
#### 1.3:
- implement 2.3.4
- update page header/footer
- fix Google Analytics
- investigate timing associated with less privileged roles
- purge ghost users

#### 1.4
- geographic data extraction UI
- resolve issues with DataPusher/DataStore latenacy
- improve timing associated with less privileged roles
- implement Swagger based Console for API experimentation
- share information on date of update and filesize
- investigate record schema

#### 1.5
- improve map preview
- move from sectors to subject
- update record schema
- implemenent DCAT
- include layernames
- make UI improvements

#### 1.6
- implement 3rd party authentication
- enable 'follow' functionality
- replace role authorization store

#### 1.7
- implement CKAN 2.5
- establish high-availability
- upgrade DB/SOLR
