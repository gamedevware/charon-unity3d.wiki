## DATA EXPORT
Exporting all/partial game data to a specified file.

```
Charon.exe DATA EXPORT --dataBase c:\myapp\gamedata.json --entities Character Item --attributes Name Description --output c:\myapp\character_and_item_names.json --outputFormat json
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
  
### --attributes  
Type: List of strings  
Description: List of attributes to export.  
* Id attribute always included
* Use space to separate multiple attributes
* You can use wildcards (\*) in the beginning and in the end of names.
* You can use identifier in \{\} instead of name.
* You can exclude certain names by using exclamaiton mark (!) at beggining of their names.
* You can data type in [] instead of name.  

Example:  
```
HealthModifier Mana
*Modifier
*Mod*
{18d4bf318f3c49688087dbed}
[Text]
Description ![LocalizedText]
!*Form*
```
  
### --languages  
Type: List of strings  
Description: List of languages to export. [Language's english name](https://docs.microsoft.com/en-us/dotnet/api/system.globalization.cultureinfo.englishname?view=netframework-4.8) is used.
* Use space to separate multiple languages
* You can use wildcards (\*) in the beginning and in the end of names.
* You can use LCID or [CultureInfo.Name](https://docs.microsoft.com/en-us/dotnet/api/system.globalization.cultureinfo.name?view=netframework-4.8) in \{\} instead of name.
* You can exclude certain names by using exclamaiton mark (!) at beggining of their names.  

Default Value: all languages.  
Example:  
```
"Spanish (Spain)"
Spanish*
{es-Es}
{3082}
!Spanish*
Spanish* !{es-Es}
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
Type: json | bson | msgpack | xml | xlsx  
Description: Format to use when saving game data.   
See [Supported Data Formats](Supported%20Data%20Formats) for more information.  
Default Value: json  
  
### --outputFormattingOptions  
Type: List of strings  
Description: Additional formatting parameters.   
Depend on selected data format.   
See [Supported Data Formats](Supported%20Data%20Formats) for more information.  
  
### --mode  
Type: Default | Publication | Localization | Extraction  
Description: Behavior on export  

| Mode         | Description                                                                                                                                          |
|--------------|------------------------------------------------------------------------------------------------------------------------------------------------------|
| Default      | Export all related data without any modification. This mode always export valid graph of documents with broken references.                           |
| Publication  | Export only 'published' data ([IsPublished](Attribute#ispublished-attribute) = true).                                                                |
| Localization | Export only [Localizable Text](Data%20Type%20Localizable%20Text) attributes and only in specified languages. Graph behaviour same as Extraction.     |
| Extraction   | Export only selected entities without any related data. This mode could export broken graph of documents so *SafeUpdate* import mode is recommended. |
