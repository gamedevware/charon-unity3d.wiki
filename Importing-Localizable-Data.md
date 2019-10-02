### DATA I18N IMPORT

Importing localizable game data from a specified file.

```
Charon.exe DATA I18N IMPORT --dataBase "c:\my app\gamedata.json" --input c:\myapp\character_loc.xliff --inputFormat xliff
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
Requirement: Required if an array of documents is being supplied.  
Description: A list of entities to import. Documents are imported into *root* lists of the entity's documents.  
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
  
### --input (required)  
Type: File | in | URL  
Description: Path to a file with data to import. Alternatively, you can use [Standart Input](https://en.wikipedia.org/wiki/Standard_streams#Standard_input_.28stdin.29) or URL.  
Example: 
```
"c:\my app\input.json"
/User/Data/input.json
http://example.com/input.json
```

### --inputFormat  
Type: auto | xliff | xliff1 | xliff2    
Description: Format to use when saving game data.   
See [Supported Data Formats](Supported%20Data%20Formats) for more information.  
Default Value: auto  
  
### --inputFormattingOptions  
Type: List of strings  
Description: Additional formatting parameters.   
Depend on selected data format.   
See [Supported Data Formats](Supported%20Data%20Formats) for more information.  