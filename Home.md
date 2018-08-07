This is the wiki for a fork of the JISC rdss-par repository for testing with Archivematica.

An example of how to install rdss-par and run its tests:
https://asciinema.org/a/f5bwj1hEjlaXIhqTwqIek5jE7

Archivematica PAR Core TODOs:

* Complete the work for the following entities: File Format, Preservation Action Type, Preservation Action,  Tools,  Properties,  Business Rules
* All entities to have - A documented Data model;   API endpoints for LIST (with filters), POST, GET, PUT;    API documented in Swagger
* Create a client app in Python to go to a master registry, get all changes since a given date, apply these changes to a slave registry (Preservica will create a Java app to do same).
* The following will not completed but could do for September: Immediate actionable update of a preservation action using CWL targeting migration first then characterisation / validation

