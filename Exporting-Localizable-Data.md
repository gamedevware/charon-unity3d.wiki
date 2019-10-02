## DATA I18N EXPORT

Exporting localizable game data to a specified file.

```
Charon.exe DATA I18N EXPORT --dataBase "c:\my app\gamedata.json" --entities Character --sourceLanguage en --targetLanguage fr --output "c:\my app\character_loc.xliff" --outputFormat xliff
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
  
### --entities
Type: List of strings  
Description: A list of entities to export. Documents are selected from the *root* list of entities. Embedded documents will be included in export. You can prevent that by removing attributes with [Document](Data%20Type%20Document) &amp; [Document List](Data%20Type%20Document%20List) types.  
* Use space to separate multiple entities
* You can use wildcards (\*) in the beginning and in the end of names.
* You can use identifier in \{\} instead of name.
* You can exclude certain names by using exclamaiton mark (!) at beggining of their names.  

Default Value: All entities  
Example: 
```
Character Item
Char*
*Modifier
*Mod*
{18d4bf318f3c49688087dbed}
Char* !Character
!*Item*
```
  
### --sourceLanguage (required)  
Type: string, [Language tag](https://msdn.microsoft.com/en-US/library/system.globalization.cultureinfo.name(v=vs.110).aspx) (BCP 47)  
Description: Source (original) language for localization.  
Example: en-US  
  
### --targetLanguage (required)  
Type: string, [Language tag](https://msdn.microsoft.com/en-US/library/system.globalization.cultureinfo.name(v=vs.110).aspx) (BCP 47)  
Description: Target language for localization.  
Example: es-ES  
  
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
Type: xliff | xliff1 | xliff2  
Description: Format to use when saving game data.   
See [Supported Data Formats](Supported%20Data%20Formats) for more information.  
Default Value: xliff2  
  
### --outputFormattingOptions  
Type: List of strings  
Description: Additional formatting parameters.   
Depend on selected data format.   
See [Supported Data Formats](Supported%20Data%20Formats) for more information.  


