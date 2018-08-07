This is the fork of the JISC rdss-par repository for testing with Archivematica.

# Archivematica PAR Core TODOs:
_echoing Preservica's list as per JohnT_

* Complete the work for the following entities: File Format, Preservation Action Type, Preservation Action,  Tools,  Properties,  Business Rules
* All entities to have - A documented Data model;   API endpoints for LIST (with filters), POST, GET, PUT;    API documented in Swagger
* Create a client app in Python to go to a master registry, get all changes since a given date, apply these changes to a slave registry (Preservica will create a Java app to do same).
* The following will not completed but could do for September: Immediate actionable update of a preservation action using CWL targeting migration first then characterisation / validation

# Tests

An example of how to install rdss-par and run its tests:
https://asciinema.org/a/f5bwj1hEjlaXIhqTwqIek5jE7

## Testing Archivematica-PAR-Core
``base url: http://parcore.dev.archivematica.org:62080``
``username: test``
``api_key: test``

``http://parcore.dev.archivematica.org:62080/api/beta/par/fileFormats?username=test&api_key=test&limit=10``

# Issues
* Beyond the JSON lint tests, how comprehensive are the other JISC PAR Core tests? They appear to be stub tests? They are all stuffed into [one file](https://github.com/artefactual-labs/rdss-par/blob/master/testing/test_main.py) at the moment, should they be split into one file per test?
* @id values are pointing to non-existent addresses ``$id": "http://www.parcore.org/schema/par-property.json/#``
* Get File Format by Type (e.g. Audio) is not supported in the spec. What/where is comprehensive list of use cases supported in PAR Core? 




