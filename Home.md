This is the fork of the JISC rdss-par repository for testing with Archivematica.

# Testing rdss-par
RDSS-PAR API paths: [https://github.com/JiscRDSS/rdss-par/blob/master/api/par-api.yaml](https://github.com/JiscRDSS/rdss-par/blob/master/api/par-api.yaml)

An example of how to install rdss-par and run its tests:
https://asciinema.org/a/f5bwj1hEjlaXIhqTwqIek5jE7

# Testing Archivematica PAR Core API
* HudMol's PAR API fork of Archivematica: [https://github.com/hudmol/archivematica/tree/par-api](https://github.com/hudmol/archivematica/tree/par-api) 
* API code: https://github.com/hudmol/archivematica/blob/c1ffc8ab3563c4570982ccc2a53fb0f69fdc7bed/src/dashboard/src/components/api/views.py#L797
* Most recent commits: [https://github.com/hudmol/archivematica/commits/par-api](https://github.com/hudmol/archivematica/commits/par-api)
* Running on test server at: ``http://parcore.dev.archivematica.org:62080``


## Current Archivematica PAR API paths:
* GET an fpr.FormatVersion by pronom_id and return it as a PAR format object ([test](http://parcore.dev.archivematica.org:62080/api/beta/par/fileFormats/fmt/30?username=test&api_key=test))
* POST a PAR format object to create an fpr.FormatVersion ... and possibly an fpr.Format and fpr.FormatGroup (_Insomnia test successful_)
* GET a list of fpr.FormatVersions as PAR format objects ([test - with 'modified after' filter'](http://parcore.dev.archivematica.org:62080/api/beta/par/fileFormats?username=test&api_key=test&modifiedAfter=2010-01-01))
* PUT a PAR tool object to update an fpr.FPTool (_Insomnia test NOT successful_)
* GET an fpr.tool by uuid and return it as a PAR tool object ([test](http://parcore.dev.archivematica.org:62080/api/beta/par/tools/fcc4e6d7-d956-40e9-af92-0e544895eb1f?username=test&api_key=test))
* POST a PAR tool object to create an fpr.FPTool (_Insomnia test successful_)
* GET a list of fpr.FPTools as PAR tool objects ([test - with 'offset' and 'limit' filters](http://parcore.dev.archivematica.org:62080/api/beta/par/tools?username=test&api_key=test&offset=10&limit=10))
* GET a list of distinct fpr.FPRule.purpose values as PAR preservation_action_type objects ([test - using a hard-coded list](http://parcore.dev.archivematica.org:62080/api/beta/par/preservation_action_types?username=test&api_key=test))
* GET a list of fpr.FPRules as PAR preservation_action objects ([test](http://parcore.dev.archivematica.org:62080/api/beta/par/preservation_actions?username=test&api_key=test&offset=10&limit=10))
* GET an fpr.FPRule as a PAR preservation_action object ([test](http://parcore.dev.archivematica.org:62080/api/beta/par/preservation_actions/111bec2e-e387-4ab9-8e95-86ce7af6adbc?username=test&api_key=test))
* PUT a PAR preservation_action object to update an fpr.FPRule (_Insomnia test successful but code is NOOP_)



## Archivematica PAR API mapping to FPR data model:
The PAR Core API will read and write data to Archivematica's Format Policy Registry. See [https://github.com/artefactual/archivematica-fpr-admin/blob/qa/1.x/fpr/models.py](https://github.com/artefactual/archivematica-fpr-admin/blob/qa/1.x/fpr/models.py)

This how the current Archivematica implementation of the PAR API map to these fields

| PAR  | Archivematica FPR |
| ------------- | ------------- |
| PAR format object | fpr.FormatVersion |


(http://parcore.dev.archivematica.org:62080/api/beta/par/fileFormats/fmt/30?username=test&api_key=test))
* POST a PAR format object to create an fpr.FormatVersion ... and possibly an fpr.Format and fpr.FormatGroup (_Insomnia test successful_)
* GET a list of fpr.FormatVersions as PAR format objects ([test - with 'modified after' filter'](http://parcore.dev.archivematica.org:62080/api/beta/par/fileFormats?username=test&api_key=test&modifiedAfter=2010-01-01))
* PUT a PAR tool object to update an fpr.FPTool (_Insomnia test NOT successful_)
* GET an fpr.tool by uuid and return it as a PAR tool object ([test](http://parcore.dev.archivematica.org:62080/api/beta/par/tools/fcc4e6d7-d956-40e9-af92-0e544895eb1f?username=test&api_key=test))
* POST a PAR tool object to create an fpr.FPTool (_Insomnia test successful_)
* GET a list of fpr.FPTools as PAR tool objects ([test - with 'offset' and 'limit' filters](http://parcore.dev.archivematica.org:62080/api/beta/par/tools?username=test&api_key=test&offset=10&limit=10))
* GET a list of distinct fpr.FPRule.purpose values as PAR preservation_action_type objects ([test - using a hard-coded list](http://parcore.dev.archivematica.org:62080/api/beta/par/preservation_action_types?username=test&api_key=test))
* GET a list of fpr.FPRules as PAR preservation_action objects ([test](http://parcore.dev.archivematica.org:62080/api/beta/par/preservation_actions?username=test&api_key=test&offset=10&limit=10))
* GET an fpr.FPRule as a PAR preservation_action object ([test](http://parcore.dev.archivematica.org:62080/api/beta/par/preservation_actions/111bec2e-e387-4ab9-8e95-86ce7af6adbc?username=test&api_key=test))
* PUT a PAR preservation_action object to update an fpr.FPRule (_Insomnia test successful but code is NOOP_)




|  | Content Cell  |
| Content Cell  | Content Cell  |















# Questions & Issues
* Get File Format by Type (e.g. Audio) is not supported in the spec. What/where is comprehensive list of use cases supported in PAR Core? 
* Archivematica FPR has more complex File Format structure than PAR (File Format, Version, & Group). Need to resolve this mapping. 

## Preservica's PAR API (pre iPres) TODO list as per JohnT

* Complete the work for the following entities: File Format, Preservation Action Type, Preservation Action,  Tools,  Properties,  Business Rules
* All entities to have - A documented Data model;   API endpoints for LIST (with filters), POST, GET, PUT;    API documented in Swagger
* Create a client app in Java to go to a master registry, get all changes since a given date, apply these changes to a slave registry.
* The following will not completed but could do for September: Immediate actionable update of a preservation action using CWL targeting migration first then characterisation / validation



