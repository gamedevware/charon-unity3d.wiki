<div id="page">

<div id="main" class="aui-page-panel">

<div id="main-header">

<div id="breadcrumb-section">

1.  <span>[Charon](index.html)</span>
2.  <span>[Documentation](65573.html)</span>
3.  <span>[Basics](1736715.html)</span>
4.  <span>[Setting up data structure](1277968.html)</span>

</div>

# <span id="title-text"> Attribute </span>

</div>

<div id="content" class="view">

<div class="page-metadata">

Created by <span class="author"> Denis Zykov</span>, last modified by
<span class="editor"> Irina Krivolapova</span> on Jun 25, 2017

</div>

<div id="main-content" class="wiki-content group">

Attribute
<span class="inline-comment-marker" data-ref="f7c588ef-9e72-4a06-9eb4-52e77198a665">is
a description of a part of a</span>
[document](https://gamedevware.com/docs/pages/viewpage.action?pageId=1736979).

Attribute must have a Name and a [Data
Type](https://gamedevware.com/docs/pages/viewpage.action?pageId=1736732).

# Attribute parameters

<div class="table-wrap">

<table>
<colgroup>
<col style="width: 12%" />
<col style="width: 57%" />
<col style="width: 29%" />
</colgroup>
<thead>
<tr class="header">
<th><p>Name</p></th>
<th><p>Description</p></th>
<th><p>Example</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>Name</p></td>
<td><p>Technical name. Used as class property name when source code is generated and column/field name when saving data to file.</p></td>
<td><p>DamageReduction</p></td>
</tr>
<tr class="even">
<td><p>Display Name</p></td>
<td><p>Text which is displayed as a form field name in the editor UI or the column name in the documents table.</p></td>
<td><p>Damage Reduction</p></td>
</tr>
<tr class="odd">
<td><p>Description</p></td>
<td><p>Text which is displayed in the editor UI under the form field and is used as a comment when source code is generated.</p></td>
<td><p>How much damage is reduced by the armor. Range from 0.0 (none) to 1.0 (all).</p></td>
</tr>
<tr class="even">
<td><p>Data Type</p></td>
<td><p>Data type defines which values can be entered via the editor UI and what type class properties will have after source code generation.</p></td>
<td><p>Number</p></td>
</tr>
<tr class="odd">
<td><p>Reference Type</p></td>
<td><p>Some data types require a reference to another entity: <a href="1736845.html">Document</a>, <a href="1736848.html">DocumentList</a>, <a href="1736850.html">DocumentReference</a>, and <a href="1736852.html">ReferenceList</a>.</p></td>
<td><br />
</td>
</tr>
<tr class="even">
<td><p>Default Value</p></td>
<td><p>When new document is created the value is set to default. Also used when the element/field has no assigned value.</p></td>
<td><p>0.0</p></td>
</tr>
<tr class="odd">
<td><p>Uniqueness</p></td>
<td><p>Uniqueness and uniqueness area for the attribute's value. Uniqueness may be enforced locally (within the document) or globally, among every document of this entity.</p></td>
<td><p>None</p></td>
</tr>
<tr class="even">
<td><p>Requirement</p></td>
<td><p>Restrictions for this attribute's value:<br />
Not Default: may not be equal to its default value.<br />
Not Empty: may not be empty</p></td>
<td><p>Not Empty</p></td>
</tr>
<tr class="odd">
<td><p>Size</p></td>
<td><p>Some data types (<a href="https://gamedevware.com/docs/pages/viewpage.action?pageId=1736837">Number</a>, <a href="https://gamedevware.com/docs/pages/viewpage.action?pageId=1736839">Integer</a> and <a href="https://gamedevware.com/docs/pages/viewpage.action?pageId=1736946">Text</a>) require a field size value.</p></td>
<td><p>4</p></td>
</tr>
<tr class="even">
<td><p>Specifications</p></td>
<td><p>Some data types (<a href="1736841.html">PickList</a>, <a href="1736843.html">Flags</a>, <a href="1736854.html">Formula</a>) require additional settings and parameters. </p>
<p>Format: <a href="https://en.wikipedia.org/wiki/Query_string#cite_note-6" class="external-link">HTTP Query String</a>.</p></td>
<td><br />
</td>
</tr>
</tbody>
</table>

</div>

# Naming restrictions

Name can contain only alphanumeric characters and 'underscore' symbol
(though it cannot begin with a number or an underscore).

The following names are reserved and cannot be used:

  - Collections

# Id Attribute

Every entity has an attribute 'Id' for identifying documents belonging
to this entity.  
'Id' must have comparable data type
([Date](1736964.html), [Time](1736835.html), [Logical,](1736831.html)
[Number](1736837.html), [Integer](1736839.html),
[PickList](1736841.html), or [Flags](1736843.html)), must have
<span class="inline-comment-marker" data-ref="bf9270e3-3cad-4f64-ae31-ab8db7b401b0">a
'Not Empty' requirement and 'Unique' uniqueness.</span>

If 'Id Generator' value is set to anything other than 'None', 'Id'
<span class="inline-comment-marker" data-ref="c0084229-4307-46f4-9b52-acdde2cbc8eb">will
be generated automatically.</span>

'Id' may not be edited or deleted after the entity is created.

# IsPublished Attribute

'IsPublished' is used to separate unpublished content from already
published.  
Published documents may not contain references to unpublished documents
(but vice versa is acceptable). This rule is checked during game data
validation.

When creating 'IsPublished' you only need to assign a Name to the
attribute; the rest will be filled in automatically.

'IsPublished' may not be changed after the entity is created.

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
