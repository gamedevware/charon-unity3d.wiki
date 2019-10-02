### GENERATE CSHARPCODE

Generating source code to work wth game data.

```
Charon.exe GENERATE CSHARPCODE --dataBase "c:\my app\gamedata.json" --namespace "MyGame.GameParameters" --output "c:\my app\gamedata.cs"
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
  
### --apiClassName  
Type: string  
Description: The name of the class providing access to the documents.  
Default Value: GameData  
  
### --documentClassName  
Type: string  
Description: Name of the base class for all entities.  
Default Value: Document  
  
### --namespace  
Type: string  
Description: Namespace to contain new generated types.  
Default Value: GameParameters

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

### --outputEncoding  
Type: string  
Description: [IANA](http://www.iana.org/) name of the encoding to use when saving source code.  
Default Value: utf-8
Example: ascii

### --options  
Type: list of strings  
Description: Source code generation parameters (see below). Use space to separate multiple parameters.  
Default Value: HideReferences HideLocalizedStrings  

| Option                                     | Flag  | Description                                                                                                        |
|--------------------------------------------|-------|--------------------------------------------------------------------------------------------------------------------|
| LazyReferences                             | 1     | "Document references will be used when they are first addressed instead of when initially loading game data. This may slightly increase loading speed." |
| HideReferences                             | 2     | Replace document reference properties with properties accessing the actual document.                               |
| HideLocalizedStrings                       | 4     | Replace properties with localized string dictionary with properties containing strings from selected localization. |
| SuppressDocumentClass                      | 16    | Document class will not be generated.                                                                              |
| SuppressApiClass                           | 32    | API class will not be generated.                                                                                   |
| SuppressCollectionClass                    | 32    | ReadOnlyList<T>, ReadOnlyDictionary<Key, Value> classes will not be generated.                                     |
| SuppressLocalizedStringClass               | 128   | LocalizedString class will not be generated.                                                                       |
| SuppressReferenceClass                     | 256   | Reference<T> class will not be generated.                                                                          |
| SuppressDataContractAttributes             | 512   | DataContract and DataMember attributes will not be added to generated classes.                                     |
| DisableExpressions                         | 1024  | Expression classes will not be generated and Formula fields will not be parsed.                                    |
| DisableJsonSerialization                   | 2048  | JSON format deserialisation classes will not be generated.                                                         |
| DisableBsonSerialization                   | 4096  | BSON format deserialisation classes will not be generated.                                                         |
| DisableMessagePackSerialization            | 8192  | Message Pack format deserialisation classes will not be generated.                                                 |
| DisableXmlSerialization                    | 16384 | XML format deserialisation classes will not be generated.                                                          |

