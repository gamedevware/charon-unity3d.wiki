A C\# formula which can be executed within the game.

**Technical name:** Formula  
**System number:** 35  
**C\# type:** special class will be generated. **UnboundExpression** class is used If the formula isn't set up via **Specifications:**.  
**Uniqueness:** May NOT be checked for uniqueness.  
**Size:** Not applicable.  
**Default Value:** *can't have default value*  

### Additional information:

Signature must be set up via **Specifications**
field.

![](attachments/1736854/1736898.png)

### Type Name
This is the name of the type being generated. Will be generated automatically if not explicitly assigned.

### Signature
**Result** is type of the returned value. **Parameter** and **Name** are
used to define function parameters (no more than 4).

If you need to use more than 4 parameters, create a special class and use it as one of the parameters.

### Special Requirements

Unity requires [C\# Eval()](https://www.assetstore.unity3d.com/en/#!/content/56706) extension to use formulas.
You will not be able to use formulas without it.  