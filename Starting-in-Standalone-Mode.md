# SERVE

Used to start data editor in standalone mode.

```
Charon.exe SERVE --dataBase c:\myapp\gamedata.json --port 50001 --launchDefaultBrowser
```

## Command parameters

Parameter: **--dataBase**  
Type: string  
Required: yes  
Description: Path to game data file. Use quotation marks if your path contains spaces.  
  
Parameter: **--port**  
Type: number, 1-65535  
Required: no  
Description: Number of an [IP port](https://en.wikipedia.org/wiki/Port_(computer_networking)) to be used by game data editor.  

Parameter: **--launchDefaultBrowser**  
Type: Flag, true/false  
Required: no  
Description: Indicates whether editor should be opened in your default browser.  