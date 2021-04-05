A list of predefined elements, allowing for a single choice only. Is stored and treated as an [Integer](Data%20Type%20Integer).

**Technical name:** PickList  
**System number:** 18  
**C\# type:**
[Enum](https://msdn.microsoft.com/en-us/library/sbbt4032.aspx)
will be generated  
**Uniqueness:** May be checked for uniqueness.  
**Size:** May be defined between 1-8 bytes. Maximum size is 8.  
**Default Value:** 0 (or equivalent pick value)  

### Additional information:

Lists must be set up via **Specifications** field.
Example:

![](attachments/1736841/1736876.png)

### Type Name
This is the name of the type being generated. Generated automatically if not explicitly assigned.

Values from the **Name** column will be used as list keys, from **Value** column - as their corresponding values.

**Name** can contain only alphanumeric characters and 'underscore' symbol (though it cannot begin with a number or an underscore).

**Name** must contain at least two characters.

![](attachments/1736841/1736877.png)