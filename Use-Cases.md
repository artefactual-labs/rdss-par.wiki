# PAR Use Cases

## Extract Metadata use case
* User Bob at Modern Institution is responsible for preserving AV content.  Modern Institution has decided to adopt EBUcore as the metadata standard for its AV holdings.  Bob discovers that a recent update to the MediaInfo tool allows him to extract metadata about AV files in EBUCore XML format. He introduces this change into his Preservation System and exports this information as a Preservation Action expressed in PAR Schema.

For an example of what this export might look like, see this PAR preservation-action json file: [https://github.com/artefactual-labs/rdss-par/blob/am-characterize-1/examples/preservationAction/mediainfo3.json](https://github.com/artefactual-labs/rdss-par/blob/am-characterize-1/examples/preservationAction/mediainfo3.json) 

* User Alice at Post-Modern Institution imports this newly published information into her Archivematica preservation system using its PAR API. Each PAR entry (i.e. the list of lines in the diagram below) is stored in her installation as JSON files on disk. She does not have to read it in JSON or even PAR schema format or have any knowledge about how Bob's system works but instead reviews it in a PAR Form that appears under Archivematica's Preservation Planning tab. 

[[https://raw.githubusercontent.com/artefactual-labs/rdss-par/master/wireframes/PreservationAction.png]]

* Alice decides that this new capability is something she wants to implement so she selects the 'Convert to FPR' option to enter it as an active 'Metadata Extraction' Rule and Command in her FPR instance for the MediaInfo tool running in her Archivematica instance. At this point the PAR information is entered into the FPR database using the following mapping, without affecting any existing FPR Commands or FPR Rules. The new FPR Rules and Command are linked to the PAR Preservation Action. 

## Business Rule Use Case

* Post-Modern Institution is deploying a preservation system for the first time, and has not yet established their own Preservation Policies or Rules.  User Bob at Modern Institution has exported his institution's policies as PAR entities (Business Rules, Preservation Actions, Tools, etc), to share with other institutions.  User Alice at Post-Modern Institution has obtained a copy of this set as json files.

See examples:
https://github.com/artefactual-labs/rdss-par/blob/business-rule-use-case-1/examples/business-rules/use-ebucore-video.json

* User Alice at Post-Modern Institution imports this newly published information into her Archivematica preservation system using its PAR API. Each PAR entry (i.e. each Business Rule and Preservation Action) is stored in her installation as JSON files on disk. She does not have to read it in JSON or even PAR schema format or have any knowledge about how Bob's system works but instead reviews it in a PAR Form that appears under Archivematica's Preservation Planning tab.

For an example of what the GUI in Archivematica might look like, see the image below:

[[https://raw.githubusercontent.com/artefactual-labs/rdss-par/master/wireframes/BusinessRule.png]]

* Alice discovers she has existing FPR rules for characterizing Quicktime videos in her Archivematica instance, that do not output EBUCore XML. She decides to apply this new PAR Business Rule, which requires disabling any existing FPR Rules that do not output EBUCore XML when characterizing quicktime movies.  She selects the 'Convert to FPR' option and any FPR Rules that apply to the same purpose and format (characterize and quicktime movie) are disabled, other than FPR Rules that are linked to a PAR preservation action listed in the Business Rule.

***
# Implementation Notes

### Extract Metadata Use Case implementation details


| PAR preservation-action | Archivematica FPR command | Note |
| ------------- | ------------- | -------------|
| id.guid | command->id ||
| description | command->description ||
| type.label | need a lookup table to map PAR type.label to FPR command->command_usage enumeration | https://github.com/artefactual/archivematica-fpr-admin/blob/qa/1.x/fpr/models.py#L356-L365 |
| tool.toolName | find uuid of existing FPTool using tool.toolName plus too.toolVersion} | https://github.com/artefactual/archivematica-fpr-admin/blob/qa/1.x/fpr/models.py#L344 |
| tool.toolVersion |  ||
| example | command->command | user will need to edit this to make it actually work https://github.com/artefactual/archivematica-fpr-admin/blob/qa/1.x/fpr/models.py#L346 |
|  | command->script_type | user will need to select from a drop down matching this: https://github.com/artefactual/archivematica-fpr-admin/blob/qa/1.x/fpr/models.py#L347-L353|

| PAR preservation-action | Archivematica FPR Rule | Note |
| ------------- | ------------- | ------------- |
| id.guid | fprule->command | |
| type.label | need a lookup table to map PAR type.label to fprule->purpose | https://github.com/artefactual/archivematica-fpr-admin/blob/qa/1.x/fpr/models.py#L302 |
| constraints.allowedFormats.id.name | fprule->format | |
### Business Rules Use Case implementation steps

1.  when converting a preservation action to an fpr command and rule - do not disable the new fpr rule being created. Do not display an 'enable rule' button.  

2. when saving preservation actions to disk, name them after the guid property of the id section.  For example, given this snippet of a preservation action:
`"id": {
    "guid": "1caa0cde-e345-44ac-8d83-51afaa7427b6",
    "namespace": "http://www.parcore.org/preservation-actions",
    "name": "MediaInfo3"
` 
The preservation action should be saved as 1caa0cde-e345-44ac-8d83-51afaa7427b6.json or 1caa0cde-e345-44ac-8d83-51afaa7427b6.CONVERTED.json, if it has been converted to FPR already.

3. add an API endpoint (api/beta/par/business_rules/)  that accepts PAR Business Rules json.  An example is at https://github.com/artefactual-labs/rdss-par/blob/business-rule-use-case-1/examples/business-rules/use-ebucore-video.json 

4. Save the json to a directory like 'imported_business_rules', in the same way preservation actions are saved. Name the saved json file using the rules id (i.e. use the guid property in the id section.  In the linked example this is 1caa0cde-e345-44ac-8d83-51afaa7427b6).

5. Add a new sub menu link in the Preservation Actions section of the UI to list Business Rules - mockup here: https://raw.githubusercontent.com/artefactual-labs/rdss-par/master/wireframes/BusinessRule.png - when the link is clicked display the list of business rules found in the imported_business_rules directory.

6. Add a 'convert to fpr' button beside each listed business rule. When the convert to fpr button is clicked, display the FPR Rules that will be disabled and the fpr rules that will be kept enabled.  Display two buttons,  confirm and cancel.

Details on how to link a PAR Business Rule to FPR Rules:
PAR Business Rules contain 3 pieces of information
* one or more formats(x-fmt/384 in the example)
* one or more preservation action types (metadata extraction in the example)
* one or more preservation actions (mediainfo3 or 1caa0cde-e345-44ac-8d83-51afaa7427b6)

FPR Rules have three properties:
* Format
* Purpose
* Command

In order to find FPR Rules that are potentially impacted by our PAR Business Rule example, we can look for FPR Rules related to format x-fmt/384 (generic mov), with the purpose 'characterization' ('characterization' is the fpr equivalent to the 'metadata extraction' preservation action type. We haven't defined a complete mapping yet, so for now, for the purposes of a proof of concept, this mapping needs to be hardcoded).

This should result in a set of 4 FPR Rules.  The 3 default rules that are enabled when Archivematica is installed, which tie to commands that run mediainfo, exiftool and ffprobe. There should also be a new 4th rule, called 'Extraction of properties for Video files using MediaInfo', assuming the Metadata Extraction Use Case above has been fully executed, and the preservation action called 'mediainfo3' has been 'converted to fpr'. 

When the mediainfo3 preservation action was converted to an FPR Command and FPR Rule, Archivematica will have recorded a relationship between them.  That is, it needs to be explicit that the mediainfo3 preservation action is related to the 'Extraction of properties for Video files using MediaInfo' FPR Rule.

Assuming this is true, then clicking the 'convert to fpr' button beside our example Business Rule should result in a screen that lists 3 FPR Rules to disable (the 3 default rules), and 1 FPR Rule to keep enabled (the 'Extraction of properties for Video files using MediaInfo' that is explicitly related to the preservation action defined in our business rule.



***


## More use case drafts

* User A at Institution X creates a new, updated preservation action (e.g. characterize raster images) in their Preservation System Y (e.g. Preservica) using known Tool Z. They want to share this new knowledge with users at different institutions. _i.e. export from Preservica using PAR model makes it easily understandable and consumable with other users at other institutions. It is a standard-compliant description independent from any one preservation system_

* User B at Institution Y is able to import the new preservation action information into their Preservation System Z (e.g. Archivematica) and read the information without it being tied to preservation system specific language. It is a standard-compliant description independent from any one preservation system. The user doesn't have to read JSON and is able to view the preservation action details in the context of the preservation system they are already familiar with (e.g. FPR for Archivematica users).

* User B at Institution Y is able to implement new Preservation Action in their live preservation system (e.g. updated Command and Rule in Archivematica FPR for an existing Tool).

* Institution X develops new characterization method for an existing file format which previously had no associated tools. Archivematica sys admin creates a new tool and associated command and rules via FPR's PAR API.



