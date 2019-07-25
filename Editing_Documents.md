<div id="page">

<div id="main" class="aui-page-panel">

<div id="main-header">

<div id="breadcrumb-section">

1.  <span>[Charon](index.html)</span>
2.  <span>[Documentation](65573.html)</span>
3.  <span>[Additional features](1736720.html)</span>
4.  <span>[Command Line Interface (CLI)](1277976.html)</span>

</div>

# <span id="title-text"> Editing documents </span>

</div>

<div id="content" class="view">

<div class="page-metadata">

Created by <span class="author"> Denis Zykov</span>, last modified on
Apr 18, 2018

</div>

<div id="main-content" class="wiki-content group">

Editing an existing document. Input data must meet the
[requirements](https://gamedevware.com/docs/pages/viewpage.action?pageId=1737229).
Only the first document from the document array will be processed.

The command merges existing document with input data. If you need to
completely replace a document, [delete](1737047.html) it first.

Example:

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` syntaxhighlighter-pre
Charon.exe DATA UPDATE --dataBase c:\myapp\gamedata.json --entity Character --input c:\myapp\character.json --inputFormat json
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

/User/Data/gamedata.json</code></pre></td>
</tr>
<tr class="even">
<td><pre><code>entity</code></pre></td>
<td><p>list of strings</p></td>
<td><p>yes</p></td>
<td><p>Name or identifier of a parent entity for the new document.</p></td>
<td><p>Character</p></td>
</tr>
<tr class="odd">
<td><pre><code>id</code></pre></td>
<td><p>string</p></td>
<td><p>no</p></td>
<td><p>ID of a document being edited. Overrides ID provided by input data.</p></td>
<td><p>MyCharacter</p></td>
</tr>
<tr class="even">
<td><pre><code>input</code></pre></td>
<td><p>file, in, url</p></td>
<td><p>yes</p></td>
<td><p>Path to a file containing the document being edited. Alternatively, you can use <a href="https://en.wikipedia.org/wiki/Standard_streams#Standard_input_.28stdin.29" class="external-link">Standart Input</a> &amp; <a href="1277976.html">URL</a>.</p></td>
<td><pre><code>&quot;c:\my app\input.json&quot;
/User/Data/input.json
http://example.com/input.json</code></pre></td>
</tr>
<tr class="odd">
<td><pre><code>inputFormat</code></pre></td>
<td><p>auto, json, bson, msgpack, xml, xlsx</p></td>
<td><p>no</p></td>
<td><p>Format of the input data. See <a href="1737062.html">Supported data formats</a> for more information. Can be identified automatically from file extension.</p>
<p>Default: auto.</p></td>
<td><br />
</td>
</tr>
<tr class="even">
<td><pre><code>inputFormattingOptions</code></pre></td>
<td><p>See <a href="1737062.html">Supported data formats</a></p></td>
<td><p>no</p></td>
<td><p>Additional formatting parameters for input data. Depend on selected data format.</p></td>
<td><br />
</td>
</tr>
<tr class="odd">
<td><pre><code>output</code></pre></td>
<td><p>file, err, null, out, url</p></td>
<td><p>no</p></td>
<td><p>Path to the file to which edited document (or error message) will be written. If the file exists, it will be overwritten. The directory must already exist. Alternatively, you can use output to <a href="https://en.wikipedia.org/wiki/Standard_streams#Standard_error_.28stderr.29" class="external-link">Standart Error</a>, <a href="https://en.wikipedia.org/wiki/Standard_streams#Standard_output_.28stdout.29" class="external-link">Standart Output</a>, <a href="https://en.wikipedia.org/wiki/Null_device" class="external-link">dev/null</a> &amp; <a href="1277976.html">URL</a>.<br />
Default: null.</p></td>
<td><pre><code>&quot;c:\my app\output.json&quot;
/User/Data/output.json
http://example.com/output.json</code></pre></td>
</tr>
<tr class="even">
<td><pre><code>outputFormat</code></pre></td>
<td><p>json, bson, msgpack, xml, xlsx</p></td>
<td><p>no</p></td>
<td><p>Format to use when saving output data. See <a href="1737062.html">Supported data formats</a> for more information.</p>
<p>Default: json.</p></td>
<td><br />
</td>
</tr>
<tr class="odd">
<td><pre><code>outputFormattingOptions</code></pre></td>
<td><p>See <a href="1737062.html">Supported data formats</a></p></td>
<td><p>no</p></td>
<td><p>Additional formatting parameters for output data. Depend on selected data format.</p></td>
<td><br />
</td>
</tr>
</tbody>
</table>

</div>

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
