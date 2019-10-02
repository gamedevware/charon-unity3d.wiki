### DATA IMPORT

Importing game data from a specified file. Data must meet the [Requirements for Imported Data](Requirements%20for%20Imported%20Data).

Example:

```
Charon.exe DATA IMPORT --dataBase c:\myapp\gamedata.json --entities Character --input c:\myapp\character_names.json --inputFormat json --mode SafeUpdate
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
Type: auto | json | bson | msgpack | xml | xlsx  
Description: Format to use when saving game data.   
See [Supported Data Formats](Supported%20Data%20Formats) for more information.  
Default Value: auto  
  
### --inputFormattingOptions  
Type: List of strings  
Description: Additional formatting parameters.   
Depend on selected data format.   
See [Supported Data Formats](Supported%20Data%20Formats) for more information.  
  
### --mode
Type: CreateAndUpdate | Create | Update | SafeUpdate | Replace | Delete  
Description: Data modification behaviour on import.  
  
| Mode            | Description                                                                                                        |
|-----------------|--------------------------------------------------------------------------------------------------------------------|
| CreateAndUpdate | Create new, update existing documents.                                                                             |
| Create          | Only create documents which are missing from target game data file.                                                |
| Update          | Only update documents which are present in target game data file.                                                  |
| SafeUpdate      |  Only update existing fields for existing documents.   Excludes creating, moving and erasing embedded documents.   |
| Replace         |  Replaces entity's root list of documents.   Existing documents will be deleted from target file.                  |
| Delete          |  Delete from target data file documents which are present in imported data file.   Id is used to identify matches. |
