## DATA VALIDATE

Checking game data for errors.

```
Charon.exe DATA VALIDATE --dataBase c:\myapp\gamedata.json --validationOptions FixErrors --output "c:\my app\report.json" --outputFormat json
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
  
### --validationOptions
Type: None | Repair
Description: Validation behavior modificators.  
  
| Option | Description                                                                                           |
|--------|-------------------------------------------------------------------------------------------------------|
| None   | Only check data                                                                                       |
| Repair | Try to repair invalid data by replacing  with default values, removing invalid values and references. |
  
### --output  
Type: File | err | null | out | URL  
Description: Path to a file to which data will be exported. If the file exists, it will be overwritten. The directory must already exist. Alternatively, you can use output to [Standart Error](https://en.wikipedia.org/wiki/Standard_streams#Standard_error_.28stderr.29"), [Standart Output](https://en.wikipedia.org/wiki/Standard_streams#Standard_output_.28stdout.29), [dev/null](https://en.wikipedia.org/wiki/Null_device) &amp; URL  
Default Value: out  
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
  
## Report formatting

Report is structured in the following way:

```
Object
    "items": Array
        Object
            "id": "<id>"
            "entityId": "<entity id>"
            "entityName": "<entity name>"
            "errors": Array
                Object
                    "path": "<logical path to field>"
                    "msg": "<error message>"
                    "type": <error code>
                EndOfObject
                // ...
            EndOfArray
        EndOfObject
    EndOfArray
EndOfObject
```