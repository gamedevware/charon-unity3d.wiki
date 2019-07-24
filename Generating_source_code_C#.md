<div id="page">

<div id="main" class="aui-page-panel">

<div id="main-header">

<div id="breadcrumb-section">

1.  <span>[Charon](index.html)</span>
2.  <span>[Documentation](65573.html)</span>
3.  <span>[Additional features](1736720.html)</span>
4.  <span>[Command Line Interface (CLI)](1277976.html)</span>

</div>

# <span id="title-text"> Generating source code (C\#) </span>

</div>

<div id="content" class="view">

<div class="page-metadata">

Created by <span class="author"> Denis Zykov</span>, last modified on
Apr 18, 2018

</div>

<div id="main-content" class="wiki-content group">

Generating source code to work wth game data.

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` syntaxhighlighter-pre
Charon.exe GENERATE CSHARPCODE --dataBase "c:\my app\gamedata.json" --namespace "MyGame.GameParameters" --output "c:\my app\gamedata.cs"
```

</div>

</div>

You can [save templates for code generation](1737056.html) for further
editing and expansion. Code can be generated using this templates by
Visual Studio, MonoDevelop or [stand-alone
utility](https://www.nuget.org/packages/GameDevWare.TextTranform/).

## Command parameters

<div class="table-wrap">

<table>
<thead>
<tr class="header">
<th><p>Parameter</p></th>
<th><p>Type</p></th>
<th><p>Required</p></th>
<th><p>Description</p></th>
<th><p>Example</p></th>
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
<td><pre><code>apiClassName</code></pre></td>
<td><p>string</p></td>
<td><p>no</p></td>
<td><p>The name of the class providing access to the documents.<br />
Default: GameData</p></td>
<td><br />
</td>
</tr>
<tr class="odd">
<td><pre><code>documentClassName</code></pre></td>
<td><p>string</p></td>
<td><p>no</p></td>
<td><p>Name of the base class for all entities.<br />
Default: Document</p></td>
<td><br />
</td>
</tr>
<tr class="even">
<td><pre><code>namespace</code></pre></td>
<td><p>string</p></td>
<td><p>no</p></td>
<td><p>Namespace to contain new generated types.<br />
Example: GameParameters</p></td>
<td><br />
</td>
</tr>
<tr class="odd">
<td><pre><code>options</code></pre></td>
<td><p>list:</p></td>
<td><p>no</p></td>
<td><p>Source code generation parameters (see below). Use space to separate multiple parameters.</p>
<p>Default: HideReferences HideLocalizedStrings</p></td>
<td><pre><code>LazyReferences HideReferences

128 16 1024</code></pre></td>
</tr>
<tr class="even">
<td><pre><code>output</code></pre></td>
<td><p>file, err, null, out, url</p></td>
<td><p>no</p></td>
<td><p>Path to the file to which source code will be written. If the file exists, it will be overwritten. The directory must already exist. Alternatively, you can use output to <a href="https://en.wikipedia.org/wiki/Standard_streams#Standard_error_.28stderr.29" class="external-link">Standart Error</a>, <a href="https://en.wikipedia.org/wiki/Standard_streams#Standard_output_.28stdout.29" class="external-link">Standart Output</a>, <a href="https://en.wikipedia.org/wiki/Null_device" class="external-link">dev/null</a> &amp; <a href="1277976.html">URL</a>.</p>
<p>Default: out.</p></td>
<td><pre><code>&quot;c:\my app\gamedata.json&quot;
/User/Data/gamedata.json
http://example.com/gamedata.json</code></pre></td>
</tr>
<tr class="odd">
<td><pre><code>outputEncoding</code></pre></td>
<td><p>string</p></td>
<td><p>no</p></td>
<td><p><a href="http://www.iana.org/" class="external-link">IANA name</a> of the encoding to use when saving source code.</p>
<p>Default: utf-8</p></td>
<td><p>ascii</p></td>
</tr>
</tbody>
</table>

</div>

## Source code generation parameters

<div class="table-wrap">

<table>
<thead>
<tr class="header">
<th><p>Parameter name</p></th>
<th><p>Value</p></th>
<th><p>Description</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><pre><code>LazyReferences</code></pre></td>
<td><p>1</p></td>
<td><p><a href="file:///C:/docs/pages/viewpage.action?pageId=1736850" class="external-link">Document references</a> will be used when they are first addressed instead of when initially loading game data.<br />
This may slightly increase loading speed.</p></td>
</tr>
<tr class="even">
<td><pre><code>HideReferences</code></pre></td>
<td><p>2</p></td>
<td><p>Replace <a href="file:///C:/docs/pages/viewpage.action?pageId=1736850" class="external-link">document reference</a> properties with properties accessing the actual document.</p></td>
</tr>
<tr class="odd">
<td><pre><code>HideLocalizedStrings</code></pre></td>
<td><p>4</p></td>
<td><p>Replace properties with <a href="https://gamedevware.com/docs/pages/viewpage.action?pageId=1736833">localized string</a> dictionary with properties containing strings from <a href="https://gamedevware.com/docs/pages/viewpage.action?pageId=1277980">selected localization</a>.</p></td>
</tr>
<tr class="even">
<td><pre><code>SuppressDocumentClass</code></pre></td>
<td><p>16</p></td>
<td><p>Document class will not be generated.</p></td>
</tr>
<tr class="odd">
<td><pre><code>SuppressApiClass</code></pre></td>
<td><p>32</p></td>
<td><p>API class will not be generated.</p></td>
</tr>
<tr class="even">
<td><pre><code>SuppressCollectionClass</code></pre></td>
<td><p>32</p></td>
<td><p>ReadOnlyList&lt;T&gt;, ReadOnlyDictionary&lt;Key, Value&gt; classes will not be generated.</p></td>
</tr>
<tr class="odd">
<td><pre><code>SuppressLocalizedStringClass</code></pre></td>
<td><p>128</p></td>
<td><p>LocalizedString class will not be generated.</p></td>
</tr>
<tr class="even">
<td><pre><code>SuppressReferenceClass</code></pre></td>
<td><p>256</p></td>
<td><p>Reference&lt;T&gt; class will not be generated.</p></td>
</tr>
<tr class="odd">
<td><pre><code>SuppressDataContractAttributes</code></pre></td>
<td><p>512</p></td>
<td><p><a href="https://msdn.microsoft.com/en-us/library/system.runtime.serialization.datacontractattribute%28v=vs.100%29.aspx" class="external-link">DataContract</a> and <a href="https://msdn.microsoft.com/en-us/library/system.runtime.serialization.datamemberattribute%28v=vs.110%29.aspx" class="external-link">DataMember</a> attributes will not be added to generated classes.</p></td>
</tr>
<tr class="even">
<td><pre><code>DisableExpressions</code></pre></td>
<td><p>1024</p></td>
<td><p>Expression classes will not be generated and <a href="https://gamedevware.com/docs/pages/viewpage.action?pageId=1736854">Formula</a> fields will not be parsed.</p></td>
</tr>
<tr class="odd">
<td><pre><code>DisableJsonSerialization</code></pre></td>
<td><p>2048</p></td>
<td><p>JSON <a href="https://gamedevware.com/docs/pages/viewpage.action?pageId=1737062">format</a> deserialisation classes will not be generated.</p></td>
</tr>
<tr class="even">
<td><pre><code>DisableBsonSerialization</code></pre></td>
<td><p>4096</p></td>
<td><p>BSON <a href="https://gamedevware.com/docs/pages/viewpage.action?pageId=1737062">format</a> deserialisation classes will not be generated.</p></td>
</tr>
<tr class="odd">
<td><pre><code>DisableMessagePackSerialization</code></pre></td>
<td><p>8192</p></td>
<td><p>Message Pack <a href="https://gamedevware.com/docs/pages/viewpage.action?pageId=1737062">format</a> deserialisation classes will not be generated.</p></td>
</tr>
<tr class="even">
<td><pre><code>DisableXmlSerialization</code></pre></td>
<td><p>16384</p></td>
<td><p>XML <a href="https://gamedevware.com/docs/pages/viewpage.action?pageId=1737062">format</a> deserialisation classes will not be generated.</p></td>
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
