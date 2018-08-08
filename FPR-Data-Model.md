### Format
**Format**: User-friendly description of a format. The one conceptual version that breaks down into multiple related FormatVersions. Eg. GIF, Word file, MPG. 
* uuid 
* description: Common name of format
* group 
* slug 

**FormatGroup**: Group/classification for formats.  Eg. image, video, audio.
* uuid 
* description 
* slug 

**FormatVersion**: the actual Format that a tool identifies. Indicates whether it is suitable for preservation and/or access.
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
