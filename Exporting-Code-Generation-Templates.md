### GENERATE TEMPLATES

Exporting code generation templates to a specified directory.

```
Charon.exe GENERATE TEMPLATES --outputDirectory "c:\my app"
```

You can [save templates for code generation](Generating%20Source%20Code%20C%23) for further
editing and extension. Code can be generated using this templates by
Visual Studio, MonoDevelop or [stand-alone
utility](https://www.nuget.org/packages/GameDevWare.TextTranform/).

## Command parameters

### --outputDirectory (required)
Type: directory
Description: Path to the directory to which templates will be written. The directory must already exist.
Example:
```
"c:\my app\templates"
/User/Templates/
```
