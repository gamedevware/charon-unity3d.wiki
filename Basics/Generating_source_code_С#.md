<div id="page">

<div id="main" class="aui-page-panel">

<div id="main-header">

<div id="breadcrumb-section">

1.  <span>[Charon](index.html)</span>
2.  <span>[Documentation](65573.html)</span>
3.  <span>[Basics](1736715.html)</span>

</div>

# <span id="title-text"> Generating source code (С\#) </span>

</div>

<div id="content" class="view">

<div class="page-metadata">

Created by <span class="author"> Denis Zykov</span>, last modified on
Jun 30, 2017

</div>

<div id="main-content" class="wiki-content group">

Game data editor can generate API for accessing game data. Currently
only C\# is supported.

# Option 1: Unity editor extension

1.  Launch Unity editor
2.  Open **Project** window by using **Window** → **Project** menu
3.  Select your game data file in **Project** window.
4.  Open **Inspector** window by using **Window** → **Inspector** menu
5.  In **Inspector** window: select **Code Generator → C Sharp**
6.  Set up your code generation parameters.

## Source code generation parameters

<div class="table-wrap">

<table>
<thead>
<tr class="header">
<th><p>Name</p></th>
<th><p>Type</p></th>
<th><p>Description</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>Auto-Generation</p></td>
<td><p>yes/no</p></td>
<td><p>Automatic code generation when data file is changed.</p></td>
</tr>
<tr class="even">
<td><p>Generation Path</p></td>
<td><p>path</p></td>
<td><p>Path to the file which the code will be saved to. If the file exists, it will be overwritten. The folders must already exist.</p>
<p>Example: Assets/Scripts/GameParams/gamedata.cs</p></td>
</tr>
<tr class="odd">
<td><p>API Class</p></td>
<td><p>string</p></td>
<td><p>The name of the class providing access to the documents.</p>
<p>Default: GameData</p>
<p>Example: CityOfWondersData</p></td>
</tr>
<tr class="even">
<td><p>Document Class</p></td>
<td><p>string</p></td>
<td><p>Name of the base class for all entities.</p>
<p>Default: Document</p>
<p>Example: Record</p></td>
</tr>
<tr class="odd">
<td><p>Namespace</p></td>
<td><p>string</p></td>
<td><p>Namespace to contain new generated types.</p>
<p>Example: Assets.Scripts.GameParams</p></td>
</tr>
<tr class="even">
<td><p>Line Endings</p></td>
<td><p>Windows<br />
Unix</p></td>
<td><p>Type of <a href="https://en.wikipedia.org/wiki/Newline" class="external-link">EOL</a> characters in the generated file. Windows uses \r\n, while Unix uses \n.</p>
<p>Default: Windows</p></td>
</tr>
<tr class="odd">
<td><p>Indentation</p></td>
<td><p>Tab<br />
TwoSpaces<br />
FourSpaces</p></td>
<td><p>Type of line indentation in the generated file.</p>
<p>Default: Tab</p></td>
</tr>
<tr class="even">
<td><p>Options</p></td>
<td><p>Flags</p></td>
<td><p>Various flags affecting code generation (see below).</p></td>
</tr>
</tbody>
</table>

</div>

## Source code generation flags

<div class="table-wrap">

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 71%" />
</colgroup>
<thead>
<tr class="header">
<th><p>Flag</p></th>
<th><p>Description</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>Lazy References</p></td>
<td><p><a href="https://gamedevware.com/docs/pages/viewpage.action?pageId=1736850">Document references</a> will be used when they are first addressed instead of when initially loading game data.</p>
<p>This may slightly increase loading speed.</p></td>
</tr>
<tr class="even">
<td><p>Hide References</p></td>
<td><p>Replace <a href="https://gamedevware.com/docs/pages/viewpage.action?pageId=1736850">document reference</a> properties with <span class="inline-comment-marker" data-ref="699d4995-45a5-4556-8a20-2e4af3ef3784">properties</span> <span class="inline-comment-marker" data-ref="34d455d6-64f6-411c-9c56-bb7973ea8755">accessing the actual document</span>.</p>
<p>Example:</p>
<pre><code>Reference&lt;Character&gt; Actor  { get; } → Character Actor { get; }</code></pre></td>
</tr>
<tr class="odd">
<td><p>Hide Localized Strings</p></td>
<td><p>Replace <a href="https://gamedevware.com/docs/pages/viewpage.action?pageId=1736833">localized string</a> properties <span class="inline-comment-marker" data-ref="c6fb8591-a5cd-4dd2-862c-71cdb1142952">with properties containing string from</span> <a href="https://gamedevware.com/docs/pages/viewpage.action?pageId=1277980">selected localization</a>.</p>
<p>Example:</p>
<pre><code>LocalizedString Name { get; } → string Name { get; }</code></pre></td>
</tr>
<tr class="even">
<td><p>Suppress Document Class</p></td>
<td><p>Document class will not be generated.</p></td>
</tr>
<tr class="odd">
<td><p>Suppress Api Class</p></td>
<td><p>API class will not be generated.</p></td>
</tr>
<tr class="even">
<td><p>Suppress Collection Class</p></td>
<td><p>ReadOnlyList&lt;T&gt;, ReadOnlyDictionary&lt;Key, Value&gt; classes will not be generated.</p></td>
</tr>
<tr class="odd">
<td><p>Suppress Localized String Class</p></td>
<td><p>LocalizedString class will not be generated.</p></td>
</tr>
<tr class="even">
<td><p>Suppress Reference Class</p></td>
<td><p>Reference&lt;T&gt; class will not be generated.</p></td>
</tr>
<tr class="odd">
<td><p>Suppress DataContract Attributes</p></td>
<td><p><a href="https://msdn.microsoft.com/en-us/library/system.runtime.serialization.datacontractattribute%28v=vs.100%29.aspx" class="external-link">DataContract</a> and <a href="https://msdn.microsoft.com/en-us/library/system.runtime.serialization.datamemberattribute%28v=vs.110%29.aspx" class="external-link">DataMember</a> attributes will not be added to generated classes.</p></td>
</tr>
<tr class="even">
<td><p>Disable Expressions</p></td>
<td><p>Expression classes will not be generated and <a href="https://gamedevware.com/docs/pages/viewpage.action?pageId=1736854">Formula</a> fields will not be parsed.</p></td>
</tr>
<tr class="odd">
<td><p>Disable Json Serialization</p></td>
<td><p>JSON <a href="https://gamedevware.com/docs/pages/viewpage.action?pageId=1737062">format</a> deserialization classes will not be generated.</p></td>
</tr>
<tr class="even">
<td><p>Disable BSON Serialization</p></td>
<td><p>BSON <a href="https://gamedevware.com/docs/pages/viewpage.action?pageId=1737062">format</a> deserialization classes will not be generated.</p></td>
</tr>
<tr class="odd">
<td><p>Disable MessagePack Serialization</p></td>
<td><p>Message Pack <a href="https://gamedevware.com/docs/pages/viewpage.action?pageId=1737062">format</a> deserialization classes will not be generated.</p></td>
</tr>
<tr class="even">
<td><p>Disable XML Serialization</p></td>
<td><p>XML <a href="https://gamedevware.com/docs/pages/viewpage.action?pageId=1737062">format</a> <span class="inline-comment-marker" data-ref="98658cfa-7c2a-479a-9e1b-4300549c2d4b">deserialization</span> classes will not be generated.</p></td>
</tr>
</tbody>
</table>

</div>

# Option 2: Standalone application

1.  Launch game data editor with [GENERATE
    CSHARPCODE](https://gamedevware.com/docs/pages/viewpage.action?pageId=1737041)
    and other parameters you want to use.
2.  API source code file should be generated. If this doesn't happen,
    check
    [logs](https://gamedevware.com/docs/pages/viewpage.action?pageId=1277990).

# Related pages

<div class="error">

Error rendering macro 'sv-contentbylabel' : null

</div>

  

</div>

</div>

</div>

<div id="footer" role="contentinfo">

<div class="section footer-body">

Document generated by Confluence on Jul 24, 2019 21:02

<div id="footer-logo">

[Atlassian](http://www.atlassian.com/)

</div>

</div>

</div>

</div>
