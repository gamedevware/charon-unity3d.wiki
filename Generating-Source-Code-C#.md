Game data editor can generate API for accessing game data. Currently
only C\# is supported.

## Option 1: Unity editor extension

1.  Launch Unity editor
2.  Open **Project** window by using **Window** → **Project** menu
3.  Select your game data file in **Project** window.
4.  Open **Inspector** window by using **Window** → **Inspector** menu
5.  In **Inspector** window: select **Code Generator → C Sharp**
6.  Set up your code generation parameters.

### Source code generation parameters

<table>
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>Auto-Generation</td>
<td>yes/no</td>
<td>Automatic code generation when data file is changed.</td>
</tr>
<tr>
<td>Generation Path</td>
<td>path</td>
<td>Path to the file which the code will be saved to. If the file exists, it will be overwritten. The folders must already exist.
Example: Assets/Scripts/GameParams/gamedata.cs</td>
</tr>
<tr>
<td>API Class</td>
<td>string</td>
<td>The name of the class providing access to the documents.
Default: GameData
Example: CityOfWondersData</td>
</tr>
<tr>
<td>Document Class</td>
<td>string</td>
<td>Name of the base class for all entities.
Default: Document
Example: Record</td>
</tr>
<tr>
<td>Namespace</td>
<td>string</td>
<td>Namespace to contain new generated types.
Example: Assets.Scripts.GameParams</td>
</tr>
<tr>
<td>Line Endings</td>
<td>Windows<br />
Unix</td>
<td>Type of <a href="https://en.wikipedia.org/wiki/Newline" >EOL</a> characters in the generated file. Windows uses \r\n, while Unix uses \n.
Default: Windows</td>
</tr>
<tr>
<td>Indentation</td>
<td>Tab<br />
TwoSpaces<br />
FourSpaces</td>
<td>Type of line indentation in the generated file.
Default: Tab</td>
</tr>
<tr>
<td>Options</td>
<td>Flags</td>
<td>Various flags affecting code generation (see below).</td>
</tr>
</tbody>
</table>

### Source code generation flags

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 71%" />
</colgroup>
<thead>
<tr class="header">
<th>Flag</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>Lazy References</td>
<td>Document references will be used when they are first addressed instead of when initially loading game data.
This may slightly increase loading speed.</td>
</tr>
<tr>
<td>Hide References</td>
<td>Replace document reference properties with properties accessing the actual document</span>.
Example:
<pre><code>Reference&lt;Character&gt; Actor  { get; } → Character Actor { get; }</code></pre></td>
</tr>
<tr>
<td>Hide Localized Strings</td>
<td>Replace localized text properties with properties containing string from selected localization.
Example:
<pre><code>LocalizedString Name { get; } → string Name { get; }</code></pre></td>
</tr>
<tr>
<td>Suppress Document Class</td>
<td>Document class will not be generated.</td>
</tr>
<tr>
<td>Suppress Api Class</td>
<td>API class will not be generated.</td>
</tr>
<tr>
<td>Suppress Collection Class</td>
<td>ReadOnlyList&lt;T&gt;, ReadOnlyDictionary&lt;Key, Value&gt; classes will not be generated.</td>
</tr>
<tr>
<td>Suppress Localized String Class</td>
<td>LocalizedString class will not be generated.</td>
</tr>
<tr>
<td>Suppress Reference Class</td>
<td>Reference&lt;T&gt; class will not be generated.</td>
</tr>
<tr>
<td>Suppress DataContract Attributes</td>
<td><a href="https://msdn.microsoft.com/en-us/library/system.runtime.serialization.datacontractattribute%28v=vs.100%29.aspx">DataContract</a> and <a href="https://msdn.microsoft.com/en-us/library/system.runtime.serialization.datamemberattribute%28v=vs.110%29.aspx">DataMember</a> attributes will not be added to generated classes.</td>
</tr>
<tr>
<td>Disable Expressions</td>
<td>Expression classes will not be generated and Formula fields will not be parsed.</td>
</tr>
<tr>
<td>Disable Json Serialization</td>
<td>JSON format deserialization classes will not be generated.</td>
</tr>
<tr>
<td>Disable BSON Serialization</td>
<td>BSON format deserialization classes will not be generated.</td>
</tr>
<tr>
<td>Disable MessagePack Serialization</td>
<td>Message Pack format deserialization classes will not be generated.</td>
</tr>
<tr>
<td>Disable XML Serialization</td>
<td>XML format deserialization classes will not be generated.</td>
</tr>
</tbody>
</table>

## Option 2: Standalone application

1.  Launch game data editor with [GENERATE CSHARPCODE](Generating%20Source%20Code%20C%23)
    and other parameters you want to use.
2.  API source code file should be generated. If this doesn't happen,
    check [logs](Working%20with%20Logs).
