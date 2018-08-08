### Format
**Format**: User-friendly description of format. Collects multiple related FormatVersions to one conceptual version. Eg. GIF, Word file
* uuid 
* description: Common name of format
* group 
* slug 

**FormatGroup**: Group/classification for formats.  Eg. image, video, audio.
* uuid 
* description 
* slug 

**FormatVersion**: the actual Format that a tool identifies. 
* uuid
* format
* version
* pronom_id
* description: 'Formal name to go in the METS file.'
* access_format 
* preservation_format 
* slug


### Rule
### Purpose
### Command
IDCommand: Command to run an IDToolConfig and parse the output. IDCommand runs 'script' (which runs an IDTool with a specific IDToolConfig) and parses the output.
* uuid 
* description = "Name to identify script"
* config = CHOICES: 'PUID','MIME type', 'File extension'
* script "Script to be executed."
* script_type = CHOICES: Bash script, Python script', Command line, 'as_is' ('No shebang needed')
* tool 'the related tool'

### Tool
