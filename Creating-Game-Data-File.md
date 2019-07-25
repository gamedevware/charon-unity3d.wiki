You will need to
[install](Installation)
either the application or Unity editor plugin before creating game data
files.

Game data editor can open/initialize an empty file or open an existing
one to try to read it and fix logical errors, if any.  
Files with broken formatting or unsupported data structure cannot be
opened.

## Option 1: Unity editor extension

1.  Right-click inside the **Project** window in your Unity editor
2.  Select **Create → Game Data → Game Data (\<format\>)** in the popup
    menu

<details>
  <summary>Click here to view ...</summary>
  
  ![](attachments/1277966/9437193.gif)
</details>

## Option 2: Standalone application

Create an empty file with an extension matching the desired [data
format](Supported%20Data%20Formats):

1.  JSON - mydata.json
2.  BSON - mydata.bson
3.  XML - mydata.xml
4.  Message Pack - mydata.msgpack

Launch game data editor with
[SERVE](Starting%20in%20Standalone%20Mode)
command and *dataBase* parameter pointing to the file you've just
created.

Made some changes in game data and save them.