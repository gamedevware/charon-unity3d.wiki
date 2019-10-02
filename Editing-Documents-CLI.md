## DATA UPDATE

Editing an existing document. Input data must meet the [Requirements for Imported Data](Requirements%20for%20Imported%20Data).
Only the first document from the document collection will be processed.

The command merges existing document with input data. If you need to
completely replace a document, [delete](Deleting%20Documents) it first.

```
Charon.exe DATA UPDATE --dataBase c:\myapp\gamedata.json --entity Character --input c:\myapp\character.json --inputFormat json
```

## Command parameters

### --dataBase (required)  
Type: string  
Description: Path to game data file. Use quotation marks if your path contains spaces.  
Example:
```
"c:\my app\gamedata.json" 
/User/Data/gamedata.json
```
  
### --entity (required)  
Type: string
Description: Name or identifier of a parent entity for the updated document.  
Example: Character  

### --id
Type: string
Description: ID of a document being updated. Overrides ID provided by input data.    
Example: Jumbo  

  
### --input (required)  
Type: File | in | URL  
Description: Path to a file with document being updated. Alternatively, you can use [Standart Input](https://en.wikipedia.org/wiki/Standard_streams#Standard_input_.28stdin.29) or URL.  
Example: 
```
"c:\my app\input.json"
/User/Data/input.json
http://example.com/input.json
```

### --inputFormat  
Type: auto | json | bson | msgpack | xml | xlsx  
Description: Format to use when saving game data.   
See [Supported Data Formats](Supported%20Data%20Formats) for more information.  
Default Value: auto  
  
### --inputFormattingOptions  
Type: List of strings  
Description: Additional formatting parameters.   
Depend on selected data format.   
See [Supported Data Formats](Supported%20Data%20Formats) for more information.  
  
### --output  
Type: File | err | null | out | URL  
Description: Path to a file for updated document (or error message). If the file exists, it will be overwritten. The directory must already exist. Alternatively, you can use output to [Standart Error](https://en.wikipedia.org/wiki/Standard_streams#Standard_error_.28stderr.29"), [Standart Output](https://en.wikipedia.org/wiki/Standard_streams#Standard_output_.28stdout.29), [dev/null](https://en.wikipedia.org/wiki/Null_device) &amp; URL  
Default Value: null  
Example: 
```
"c:\my app\output.json"
/User/Data/output.json
http://example.com/push/
ftp://example.com/data.json
```
  
### --outputFormat  
Type: json | bson | msgpack | xml | xlsx  
Description: Format to use when saving game data.   
See [Supported Data Formats](Supported%20Data%20Formats) for more information.  
Default Value: json  
  
### --outputFormattingOptions  
Type: List of strings  
Description: Additional formatting parameters.   
Depend on selected data format.   
See [Supported Data Formats](Supported%20Data%20Formats) for more information.  
