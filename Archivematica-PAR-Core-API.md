This is the fork of the JISC rdss-par repository for testing with Archivematica.

# Testing rdss-par
RDSS-PAR API paths: [https://github.com/JiscRDSS/rdss-par/blob/master/api/par-api.yaml](https://github.com/JiscRDSS/rdss-par/blob/master/api/par-api.yaml)

An example of how to install rdss-par and run its tests:
https://asciinema.org/a/f5bwj1hEjlaXIhqTwqIek5jE7

# Testing Archivematica PAR Core API
* HudMol's PAR API fork of Archivematica: [https://github.com/hudmol/archivematica/tree/par-api](https://github.com/hudmol/archivematica/tree/par-api) 
* Most recent commits: [https://github.com/hudmol/archivematica/commits/par-api](https://github.com/hudmol/archivematica/commits/par-api)
* Running on test server at: ``http://parcore.dev.archivematica.org:62080``
* Sample request ``http://parcore.dev.archivematica.org:62080/api/beta/par/fileFormats?username=test&api_key=test&limit=10``

## Archivematica FPR data model
The PAR Core API will read and write data to Archivematica's Format Policy Registry. This is its current data model.
### Format
**Format**: User-friendly description of format. Collects multiple related FormatVersions to one conceptual version. Eg. GIF, Word file
*     uuid 
*     description: Common name of format
*     group 
*     slug 

**FormatGroup**: Group/classification for formats.  Eg. image, video, audio.
*     uuid 
*     description 
*     slug 

**FormatVersion**: the actual Format that a tool identifies. 
*     uuid
*     format
*     version
*     pronom_id
*     description: 'Formal name to go in the METS file.'
*     access_format 
*     preservation_format 
*     slug


### Rule
### Purpose
### Command
### Tool

## Archivematica PAR API mapping to FPR data model:

## Currently supported Archivematica PAR API paths:












# Questions & Issues
* Beyond the JSON lint tests, The other JISC PAR Core tests are all stuffed into [one file](https://github.com/artefactual-labs/rdss-par/blob/master/testing/test_main.py)
* is Archivematica PAR Core expected to be able to run the same tests?
* Get File Format by Type (e.g. Audio) is not supported in the spec. What/where is comprehensive list of use cases supported in PAR Core? 
* @id values are pointing to non-existent addresses ``$id": "http://www.parcore.org/schema/par-property.json/#``

## Preservica's PAR API (pre iPres) TODO list as per JohnT

* Complete the work for the following entities: File Format, Preservation Action Type, Preservation Action,  Tools,  Properties,  Business Rules
* All entities to have - A documented Data model;   API endpoints for LIST (with filters), POST, GET, PUT;    API documented in Swagger
* Create a client app in Java to go to a master registry, get all changes since a given date, apply these changes to a slave registry.
* The following will not completed but could do for September: Immediate actionable update of a preservation action using CWL targeting migration first then characterisation / validation



