**Linux** and **Mac OS X** users can only use Charon.exe with **Mono**.
Read [Requirements](Requirements) for more information.

# Basics

To run command terminal in Windows you need to run **cmd.exe** or
[Command Prompt](https://en.wikipedia.org/wiki/Cmd.exe) application from
**Start** menu. In Mac OS X you need to run
[Terminal](https://en.wikipedia.org/wiki/Terminal_\(macOS\)) application
from **Spotlight**.

Game data editor can use various commands to access or alter game data.
Commands have the following syntax:

```
Charon.exe COMMAND --parameterName1 value1
```

Parameters can have more than one value. Use space to separate values.

```
Charon.exe COMMAND --fruits banana orange "green apple" mango
```

If your value contains a space, put it inside the quotation marks.
Escape characters and other rules depend on the OS you are running.

```
Charon.exe COMMAND --path "c:\my application\my path.txt"
```

Some commands will work without a value (e.g. flag)

```
Charon.exe COMMAND --allHandsOnDeck
```

# Help
To display list of available commands type `HELP` command.
```
Charon.exe HELP
```
To display description of command type `HELP [command name]`
```
Charon.exe HELP SERVE
```

# Standard parameters

Parameter: **--verbose**    
Type: Flag    
Description: Flag, indicating that appliсation should use detailed logs. Used for debugging.    

Parameter: **--noPrompt**    
Type: Flag    
Description: Flag, restricting requests for user input. Some applications must run in a [non-interactive](https://en.wikipedia.org/wiki/Interactive_computing) mode (e.g. automatization scripts).    

Parameter: **--resetPrefs**    
Type: Flag    
Description: Flag, indicating that all user preferences must be reset on launch. Used to fix issues with incorrect application settings.    

# Environment variables

Variable: **CHARON_APP_DATA**    
Type: directory    
Description: Overrides path to user settings and logs. Default:    
Windows: C:\\Users\\[user]\\AppData\\Roaming\\Charon\\    
OSx: /Users/[user]/.config/Charon    
Linux: /home/[user]/.config/Charon    

Variable: **CHARON_SERVER**    
Type: URL    
Description: Overrides server URL. (not used currently)

Variable: **CHARON_LANGUAGE**    
Type: string    
Description: Overrides UI language selection. (not used currently)

# URL input/output parameters

Some command accept 
[URL](https://en.wikipedia.org/wiki/Uniform_Resource_Identifier) as
input/output parameter. Table below show supported URL schemes:

| Scheme    | Input parameter             | Output parameter                                        |
| --------- | --------------------------- | ------------------------------------------------------- |
| HTTP\[S\] | A GET request will be sent  | A POST request with body containing output will be sent |
| FTP       | A RETR command will be sent | A STOR command with output content will be sent         |
| FILE      | File will be read           | File will be written                                    |

Any authentication data could be passed in *user* part of
[URL](https://en.wikipedia.org/wiki/Uniform_Resource_Identifier).

# Supported commands

  - [Starting in Standalone Mode](Starting%20in%20Standalone%20Mode)
  - [Exporting Data](Exporting%20Data)
  - [Importing Data](Importing%20Data)
  - [Exporting Localizable Data](Exporting%20Localizable%20Data)
  - [Importing Localizable Data](Importing%20Localizable%20Data)
  - [Getting Localization Language List](Getting%20Localization%20Language%20List)
  - [Backing Up](Backing%20Up)
  - [Restoring from Backup](Restoring%20from%20Backup)
  - [Checking for Errors](Checking%20for%20Errors)
  - [Generating Source Code (C\#)](Generating%20Source%20Code%20C%23)
  - [Exporting Code Generation Templates](Exporting%20Code%20Generation%20Templates)
  - [Creating Documents](Creating%20Documents)
  - [Editing Documents](Editing%20Documents)
  - [Deleting Documents](Deleting%20Documents)
  - [Finding Documents](Finding%20Documents)
  - [Checking Game Data File Version](Checking%20Game%20Data%20File%20Version)
  - [Checking Application Version](Checking%20Application%20Version)
  - [Report a Bug](Report%20a%20Bug)