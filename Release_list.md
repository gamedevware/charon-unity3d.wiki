<div id="page">

<div id="main" class="aui-page-panel">

<div id="main-header">

<div id="breadcrumb-section">

1.  <span>[Charon](index.html)</span>
2.  <span>[Documentation](65573.html)</span>
3.  <span>[Troubleshooting](1736723.html)</span>

</div>

# <span id="title-text"> Release list </span>

</div>

<div id="content" class="view">

<div class="page-metadata">

Created by <span class="author"> Denis Zykov</span>, last modified by
<span class="editor"> Build Server</span> on Mar 04, 2019

</div>

<div id="main-content" class="wiki-content group">

<div class="table-wrap">

<table>
<thead>
<tr class="header">
<th>Version</th>
<th>Release Notes</th>
<th>Date</th>
<th>File</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><span class="string">2019.1.2.0</span></td>
<td># 2019.1.2<br />
fixed error with asset generation in Unity<br />
fixed code generation on gamedata file with empty ProjectSettings</td>
<td><span class="string">03/04/2019</span></td>
<td><p><a href="https://gamedevware.com/service/api/Build?fileId=5c7cd2d6e62a9939aa958adc" class="external-link">Charon_Bundle_2019_1_2_0.zip</a></p>
<p>Size: 5.19 MiB</p>
<p>MD5: ef595844cf8c7e965235eed824e1a647</p></td>
</tr>
<tr class="even">
<td><span class="string">2019.1.1.0</span></td>
<td># 2019.1.0<br />
fixed error with unbound formulas in generated code<br />
fixed 'Generate Code &amp; Asset' routine</td>
<td><span class="string">03/03/2019</span></td>
<td><p><a href="https://gamedevware.com/service/api/Build?fileId=5c7c2470e62a9939aa958a84" class="external-link">Charon_Bundle_2019_1_1_0.zip</a></p>
<p>Size: 5.19 MiB</p>
<p>MD5: 1dee11ada3d6c7459c04da884953c9e8</p></td>
</tr>
<tr class="odd">
<td><span class="string">2019.1.0.0</span></td>
<td># 2019.1.0<br />
fixed error with unbound formulas in generated code<br />
fixed 'Generate Code &amp; Asset' routine</td>
<td><span class="string">03/03/2019</span></td>
<td><p><a href="https://gamedevware.com/service/api/Build?fileId=5c7c0698e62a9939aa958a2a" class="external-link">Charon_Bundle_2019_1_0_0.zip</a></p>
<p>Size: 5.19 MiB</p>
<p>MD5: ee94b4d4fbb8ecdf411ca7fd4dec780e</p></td>
</tr>
<tr class="even">
<td><span class="string">2018.4.7.0</span></td>
<td># 2018.4.7<br />
fixed bug with wrong nullable types de-serialziation (zeroes are deserialized instead of nulls)<br />
fixed bug with Date type saving from UI (wrong day is saved)<br />
fixed bug with unbound formula code generation (formula without signature cause compilation errors)<br />
fixed error in patching logic during game data loading<br />
added option to display game data patching during loading. This will give some performance improvement and reduce amount of generated code.</td>
<td><span class="string">12/26/2018</span></td>
<td><p><a href="https://gamedevware.com/service/api/Build?fileId=5c2397d2e62a9939aa9589d1" class="external-link">Charon_Bundle_2018_4_7_0.zip</a></p>
<p>Size: 5.19 MiB</p>
<p>MD5: 0444e26fc34de62b771778780bf32e7a</p></td>
</tr>
<tr class="odd">
<td><span class="string">2018.4.6.0</span></td>
<td># 2018.4.6<br />
fixed exporting to XSLX from web interface<br />
fixed no errors while saving record with duplicate id (in embedded documents)<br />
fixed save/update error display in UI<br />
added 'DATA CREATEPATCH' CLI command which could extract difference between two databases into patch file<br />
added 'DATA APPLYPATCH' CLI command which apply patch file to existing database<br />
added 'patch' parameter to generated GameData class. This extension allowing 'load-time' patching of game data.<br />
relaxed validity checks on 'Bulk Update' operations (Import, Import Localization etc)<br />
added few fixes in 'Bulk Update' operations to track metadata change.<br />
moved 'notes' field in LocalizedText attributes to the last place in document<br />
upgraded publication mode of Export to better stripping redundant data (null values, empty lists, zeros)<br />
fixed order of 'ToolsVersion' and 'ChangeNumber' fields in game data file (they are switches randomly on save)<br />
fixed validation command with 'Repair' now saving changes if migration occurs. ('Validation+Repair' could be used as 'Migration' substitution)</td>
<td><span class="string">12/17/2018</span></td>
<td><p><a href="https://gamedevware.com/service/api/Build?fileId=5c181582e62a9939aa958972" class="external-link">Charon_Bundle_2018_4_6_0.zip</a></p>
<p>Size: 5.19 MiB</p>
<p>MD5: 81501e3ac47948242f953bd6e89657af</p></td>
</tr>
<tr class="even">
<td><span class="string">2018.4.5.0</span></td>
<td># 2018.4.5<br />
fixed path resolution on Unix like systems</td>
<td><span class="string">10/29/2018</span></td>
<td><p><a href="https://gamedevware.com/service/api/Build?fileId=5bd7603ce62a9939aa9588bf" class="external-link">Charon_Bundle_2018_4_5_0.zip</a></p>
<p>Size: 5.07 MiB</p>
<p>MD5: 33ebe97d863aee314cf508d0eb733070</p></td>
</tr>
<tr class="odd">
<td><span class="string">2018.4.4.0</span></td>
<td># 2018.4.4<br />
fixed opening files with spaces in path</td>
<td><span class="string">10/23/2018</span></td>
<td><p><a href="https://gamedevware.com/service/api/Build?fileId=5bcf7063e62a9939aa958869" class="external-link">Charon_Bundle_2018_4_4_0.zip</a></p>
<p>Size: 4.85 MiB</p>
<p>MD5: b27968109d27ebb47fe35771ce910a4a</p></td>
</tr>
<tr class="even">
<td><span class="string">2018.4.3.0</span></td>
<td># 2018.4.3<br />
added configurable 'Display Name Attribute' for Entity<br />
fixed Formula type lookup code<br />
fixed code generation for data with disabled formulas</td>
<td><span class="string">10/15/2018</span></td>
<td><p><a href="https://gamedevware.com/service/api/Build?fileId=5bc4c90fe62a9939aa9587be" class="external-link">Charon_Bundle_2018_4_3_0.zip</a></p>
<p>Size: 4.85 MiB</p>
<p>MD5: 9021ef9fcd89216dd3e0c36a9d41d7ed</p></td>
</tr>
<tr class="odd">
<td><span class="string">2018.4.2.0</span></td>
<td># 2018.4.2<br />
fixed XLIFF import error with text containing XML entities<br />
updated C# code generation templates (BSON, MessagePack deserialization errors are fixed)</td>
<td><span class="string">10/15/2018</span></td>
<td><p><a href="https://gamedevware.com/service/api/Build?fileId=5bc4ca97e62a9939aa958817" class="external-link">Charon_Bundle_2018_4_2_0.zip</a></p>
<p>Size: 4.85 MiB</p>
<p>MD5: a48484b5a02d924a6c379436146d9438</p></td>
</tr>
<tr class="even">
<td><span class="string">2018.4.1.0</span></td>
<td># 2018.4.1<br />
added new export mode 'Extraction' for exporting valid sub-graph, while default mode is exporting fragment of data.<br />
added --credentials parameter to most CLI method. It is used for authentication on remote server.<br />
added support for de-duplicating 'Custom' ids<br />
added additional data stripping in 'Publication' export mode<br />
added few optimizations in generated C# code<br />
fixed few bugs with data CLI and it's parameters<br />
fixed errors with i18n import/export and Arabic language<br />
fixed errors with i18n import/export CLI parameters<br />
fixed error with BSON Object Id generator<br />
fixed search box in UI, now it's properly searching inside all attributes of documents</td>
<td><span class="string">09/13/2018</span></td>
<td><p><a href="https://gamedevware.com/service/api/Build?fileId=5b9a3f1ce62a9939aa9586fc" class="external-link">Charon_Bundle_2018_4_1_0.zip</a></p>
<p>Size: 4.85 MiB</p>
<p>MD5: 184b42ab05070adbd399215a2cee52d2</p></td>
</tr>
<tr class="odd">
<td><span class="string">2018.2.1.0</span></td>
<td># 2018.2.1<br />
fixed relative paths in --input and --output parameters of CLI<br />
UI: fixed default display name generation for Attributes for numbers and acronyms<br />
<br />
# 2018.2.0<br />
added 'ChangeNumber' field to game data file and 'changeField' private field to generated game data class. This allows to track version of game data from code.<br />
added 'primaryLanguage', 'languages' private fields to generated game data class.<br />
fixed 'SupportedLanguages' property value for generated game data class. It is filled with actual data from 'ProjectSettings' entity from file.<br />
fixed conditional expression parsing (a ? b : c) for method call in place of 'b'<br />
</td>
<td><span class="string">05/22/2018</span></td>
<td><p><a href="https://gamedevware.com/service/api/Build?fileId=5b03b82be62a9903188e454e" class="external-link">Charon_Bundle_2018_2_1_0.zip</a></p>
<p>Size: 5.12 MiB</p>
<p>MD5: 3dbf1d47b5092749e4172c1b29dbece7</p></td>
</tr>
<tr class="even">
<td><span class="string">2018.2.0.0</span></td>
<td># 2018.2.0<br />
added 'ChangeNumber' field to game data file and 'changeField' private field to generated game data class. This allows to track version of game data from code.<br />
added 'primaryLanguage', 'languages' private fields to generated game data class.<br />
fixed 'SupportedLanguages' property value for generated game data class. It is filled with actual data from 'ProjectSettings' entity from file.<br />
fixed conditional expression parsing (a ? b : c) for method call in place of 'b'<br />
</td>
<td><span class="string">05/22/2018</span></td>
<td><p><a href="https://gamedevware.com/service/api/Build?fileId=5b03b7eee62a9903188e44fa" class="external-link">Charon_Bundle_2018_2_0_0.zip</a></p>
<p>Size: 5.12 MiB</p>
<p>MD5: c2c292a2b0073fd6550dd62593c3cb23</p></td>
</tr>
<tr class="odd">
<td><span class="string">2018.1.2.0</span></td>
<td># 2018.1.2<br />
added URL download/upload capabilities to all API commands e.g. importing from 'ftp://example.com/data.xml' or exporting to 'http://example.com/upload'</td>
<td><span class="string">04/17/2018</span></td>
<td><p><a href="https://gamedevware.com/service/api/Build?fileId=5ad5d334e62a9923b819bb8e" class="external-link">Charon_Bundle_2018_1_2_0.zip</a></p>
<p>Size: 5.12 MiB</p>
<p>MD5: 98677042ff25d072a9831cf8a42ff3b9</p></td>
</tr>
<tr class="even">
<td><span class="string">2018.1.1.0</span></td>
<td># 2018.1.1<br />
fixed bug with 'report issue' action<br />
<br />
# 2018.1.0<br />
fixed bug which cause data loss on entity and attribute renaming<br />
fixed bug with localization import<br />
updated t4 code generation templates<br />
<br />
# 2017.4.4<br />
default value fix<br />
added boolean to valid types for identifier<br />
close button fix<br />
fix id generation for non number types<br />
<br />
# 2017.4.3<br />
added local Clipboard<br />
fixed C# code generation template (Visitor class)<br />
fixed inner document tools visibility<br />
<br />
# 2017.4.2<br />
added pretty names for PickList/Flag names<br />
fixed bug with attribute rename<br />
fixed bug with new sub-document's id can't be changed<br />
fixed bug with id repair<br />
fixed validation messages<br />
fixed precision on numbers (separated display from edit precision)<br />
fixed error with editing IsPublished attribute</td>
<td><span class="string">04/11/2018</span></td>
<td><p><a href="https://gamedevware.com/service/api/Build?fileId=5acde622e62a995ba218e759" class="external-link">Charon_Bundle_2018_1_1_0.zip</a></p>
<p>Size: 5.12 MiB</p>
<p>MD5: eb7524039e52563aa4d4c2a500f06e62</p></td>
</tr>
</tbody>
</table>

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
