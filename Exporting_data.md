<div id="page">

<div id="main" class="aui-page-panel">

<div id="main-header">

<div id="breadcrumb-section">

1.  <span>[Charon](index.html)</span>
2.  <span>[Documentation](65573.html)</span>
3.  <span>[Additional features](1736720.html)</span>
4.  <span>[Command Line Interface (CLI)](1277976.html)</span>

</div>

# <span id="title-text"> Exporting data </span>

</div>

<div id="content" class="view">

<div class="page-metadata">

Created by <span class="author"> Denis Zykov</span>, last modified on
Apr 18, 2018

</div>

<div id="main-content" class="wiki-content group">

Exporting all/partial game data to a specified file.

Example:

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` syntaxhighlighter-pre
Charon.exe DATA EXPORT --dataBase c:\myapp\gamedata.json --entities Character Item --attributes Name Description --output c:\myapp\character_and_item_names.json --outputFormat json
```

</div>

</div>

## Command parameters

<div class="table-wrap">

<table>
<thead>
<tr class="header">
<th><span>Parameter</span></th>
<th><span>Type</span></th>
<th><span>Required</span></th>
<th><span>Description</span></th>
<th><span>Example</span></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><pre><code>dataBase</code></pre></td>
<td><p>string</p></td>
<td><p>yes</p></td>
<td><p>Path to game data file. Use quotation marks if your path contains spaces.</p></td>
<td><pre><code>&quot;c:\my app\gamedata.json&quot;

  

  </code></pre>
<pre><code>/User/Data/gamedata.json</code></pre></td>
</tr>
<tr class="even">
<td><pre><code>entities</code></pre></td>
<td><p>list of strings</p></td>
<td><p>no</p></td>
<td><p>A list of entities to export. Documents are selected from the <em>root</em> list of entities. Embedded documents will be included in export. You can prevent that by removing attributes with <a href="https://gamedevware.com/docs/pages/viewpage.action?pageId=1736845">Document</a> &amp; <a href="https://gamedevware.com/docs/pages/viewpage.action?pageId=1736848">Document list</a> types.</p>
<ul>
<li>You can use wildcards (*) in the beginning and in the end of names.</li>
<li>You can use identifier in { } instead of entity name.</li>
<li>You can exclude certain names by using exclamaiton mark (!).</li>
</ul>
<p>Default: all entities.</p></td>
<td><p>Character<br />
Char*<br />
*Modifier<br />
*Mod*<br />
{18d4bf318f3c49688087dbed}<br />
Char* !Character<br />
!*Item*</p></td>
</tr>
<tr class="odd">
<td><pre><code>attributes</code></pre></td>
<td><p>list of strings</p></td>
<td><p>no<sup>1</sup></p></td>
<td><p>List of attributes to export.</p>
<ul>
<li>You can use wildcards (*) in the beginning and in the end of attribues.</li>
<li>You can use identifier in { } instead of an attribute name.</li>
<li>You can use data type in []</li>
<li>You can apply exclusion filter by using exclamaiton mark (!).</li>
</ul>
<p>Default: all attributes.</p></td>
<td><p>Name<br />
*Modifier<br />
*Mod*<br />
{18d4bf318f3c49688087dbed}<br />
[Text]<br />
Description ![LocalizedText]<br />
!*Form*</p></td>
</tr>
<tr class="even">
<td><pre><code>languages</code></pre></td>
<td><p>list of languages</p></td>
<td><p>no<sup>1</sup></p></td>
<td><p>List of languages to export.</p>
<ul>
<li>You can use wildcards (*) in the beginning and in the end of a language.</li>
<li>You can use identifier in { } instead of a language name.</li>
<li>You can apply exclusion filter by using exclamaiton mark (!).</li>
</ul>
<p>Default: all languages.</p></td>
<td><p>"Spanish (Spain)"<br />
Spanish*<br />
{es-Es}<br />
{3082}</p>
<p>!Spanish*<br />
Spanish* !{es-Es}</p></td>
</tr>
<tr class="odd">
<td><pre><code>output</code></pre></td>
<td><p>file, err, null, out, url</p></td>
<td><p>no</p></td>
<td><p>Path to a file to which data will be exported. If the file exists, it will be overwritten. The directory must already exist. Alternatively, you can use output to <a href="https://en.wikipedia.org/wiki/Standard_streams#Standard_error_.28stderr.29" class="external-link">Standart Error</a>, <a href="https://en.wikipedia.org/wiki/Standard_streams#Standard_output_.28stdout.29" class="external-link">Standart Output</a>, <a href="https://en.wikipedia.org/wiki/Null_device" class="external-link">dev/null</a> &amp; <a href="1277976.html">URL</a>.</p>
<p>Default: out.</p></td>
<td><pre><code>&quot;c:\my app\output.json&quot;
/User/Data/output.json
http://example.com/push/
ftp://example.com/data.json</code></pre></td>
</tr>
<tr class="even">
<td><pre><code>outputFormat</code></pre></td>
<td><p>json, bson, msgpack, xml, xlsx</p></td>
<td><p>no</p></td>
<td><p>Format to use when saving game data. See <a href="1737062.html">Supported data formats</a> for more information</p>
<p>Default: json.</p></td>
<td><br />
</td>
</tr>
<tr class="odd">
<td><pre><code>outputFormattingOptions</code></pre></td>
<td><p>See <a href="1737062.html">Supported data formats</a></p></td>
<td><p>no</p></td>
<td><p>Additional formatting parameters. Depend on selected data format.</p></td>
<td><br />
</td>
</tr>
<tr class="even">
<td><pre><code>mode</code></pre></td>
<td><p>list: Default, Publication</p></td>
<td><p>no</p></td>
<td><p>Export mode:</p>
<ul>
<li>Default - standard export</li>
<li>Publication - exporting only 'published' data (<a href="https://gamedevware.com/docs/pages/viewpage.action%253fpageId=1736977">IsPublished</a> = true).</li>
</ul>
<p>Default: Default.</p></td>
<td><br />
</td>
</tr>
</tbody>
</table>

</div>

<sup>1</sup> Only partial data will be exported. It is recommended to
[import](https://gamedevware.com/docs/pages/viewpage.action%253fpageId=1737033)
partial data using *SafeUpdate* mode.

## Related pages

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
