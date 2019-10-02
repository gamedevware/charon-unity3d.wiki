### DATA RESTORE

Restoring game data from a specified back-up file.

```
Charon.exe DATA RESTORE --dataBase c:\myapp\gamedata.json --input c:\myapp\backup.xml --inputFormat xml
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

## Requirements for restored data

JSON, BSON, XML and MessagePack format data must have be structured in
one the following way.

```
Object
    "Collections": Object
        "<EntityName>": Array
            Object
                "Id": 1 
		"<Attribute>": <Value> 
		// ...
            EndOfObject
        EndOfArray
    EndOfObject
EndOfObject
```