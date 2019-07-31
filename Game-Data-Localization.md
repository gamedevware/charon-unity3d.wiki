Game data editor supports storing text data in multiple languages by
using [Localizable text](Data%20Type%20Localizable%20Text) attributes.

You can set up your language list in *Project Settings*.

There are two ways to pass localizable text to a third party (e.g. for
localization or editing):

  - You can export all localizable text data as
    [XLSX](https://en.wikipedia.org/wiki/Office_Open_XML) spreadsheet
  - You can use special localization format
    [XLIFF](https://en.wikipedia.org/wiki/XLIFF) (XML Localization
    Interchange File Format)

# Export to XLSX

To export your text data as XLSX you need to run [DATA EXPORT](Exporting%20Data) with a certain set of parameters:

```
Charon.exe DATA EXPORT --dataBase "c:\my app\gamedata.json" --attributes [LocalizedText] --output "c:\my app\myloc.xlsx" --outputFormat xlsx
```

Use *--attributes \[LocalizedText\]* parameter to indicate that only the
attributes containing localizable text should be exported.

Additional columns may be present in export files. They are required for
correct import of localized data later.

When your data is processed (e.g. translated), you can import it using
[DATA IMPORT](Importing%20Data) in *SafeUpdate* mode:

```
Charon.exe DATA IMPORT --dataBase "c:\my app\gamedata.json" --input "c:\my app\myloc.xlsx" --inputFormat xlsx --mode SafeUpdate
```

# Export to XLIFF

To export your text data as XLIFF you need to run [DATA I18N EXPORT](Exporting%20Localizable%20Data) with a certain set of parameters:

```
Charon.exe DATA I18N EXPORT --dataBase "c:\my app\gamedata.json" --sourceLanguage en --targetLanguage fr --output "c:\my app\myloc.xliff" --outputFormat xliff
```

  - Use *--outputFormat* parameter to indicate the exact format of
    exported data. It can be either
    [xliff](http://docs.oasis-open.org/xliff/xliff-core/xliff-core.html),
    [xiff1](http://docs.oasis-open.org/xliff/xliff-core/xliff-core.html),
    or
    [xliff2](http://docs.oasis-open.org/xliff/xliff-core/v2.0/xliff-core-v2.0.html).
  - Use *--sourceLanguage* to indicate what language is the 'source'
    (i.e. the language text is being translated from) for the
    translation, and *--targetLanguage* to indicate 'target' language
    (i.e. the language text is being translated to).

Use [DATA I18N LANGUAGES](Getting%20Localization%20Language%20List) command to see the list of all
supported languages.

After processing your data you can import it by using [DATA I18N IMPORT](Importing%20Localizable%20Data) command:

```
Charon.exe DATA I18N IMPORT --dataBase "c:\my app\gamedata.json" --input "c:\my app\myloc.xliff"
```