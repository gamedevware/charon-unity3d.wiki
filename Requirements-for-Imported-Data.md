## Imported Data Structure

JSON, BSON, XML and Message Pack-format data must have be structured in one of the following ways:

### Export command result

This structure mirrors data storage format.

```
Object
    "Collections": Object
        "<EntityName>": Array
            Object
                "Id": 1
                "<Attribute>": <Value>
		...
            EndOfObject
        EndOfArray
    EndOfObject
EndOfObject
```

### Document collection list

```
Object
    "<EntityName>": Array
        Object
            "Id": 1
            "<Attribute>": <Value>
            ...
        EndOfObject
    EndOfArray
EndOfObject
```

### Document list

Since it is impossible to heuristically guess right entity, 
**entities** parameter must exist and must contain strictly
one element.

```
Array
    Object
        "Id": 1
        "<Attribute>": <Value>
	...
    EndOfObject
EndOfArray
```

### Single document

Since it is impossible to heuristically guess right entity, 
**entities** parameter must exist and must contain strictly one element.  

```
Object
    "Id": 1
    "<Attribute>": <Value>
    ...
EndOfObject
```
