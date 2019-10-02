### DATA I18N LANGUAGES

Getting a list of supported localizations. Source language always shows
up first in the list.

```
Charon.exe DATA I18N LANGUAGES --dataBase "c:\my app\gamedata.json" --output out --outputFormat json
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
Type: json, bson, msgpack, xml, xlsx, list, table  
Description: Format to use when saving game data.   
In addition to default data formats there is *table* where entries are delimited with *newline* symbol and *list* where entries are delimited with *space* symbol.  
See [Supported Data Formats](Supported%20Data%20Formats) for more information.  
Default Value: json  
  
### --outputFormattingOptions  
Type: List of strings  
Description: Additional formatting parameters.   
Depend on selected data format.   
See [Supported Data Formats](Supported%20Data%20Formats) for more information.  