Attribute is a description of a part of a [document](Document).

Attribute must have a Name and a [Data Type](Data%20Types).

## Attribute parameters

<table>
<thead>
<tr>
<th>Name</th>
<th>Description</th>
<th>Example</th>
</tr>
</thead>
<tbody>
<tr>
<td>Name</td>
<td>Technical name. Used as class property name when source code is generated and column/field name when saving data to file.</td>
<td>DamageReduction</td>
</tr>
<tr>
<td>Display Name</td>
<td>Text which is displayed as a form field name in the editor UI or the column name in the documents table.</td>
<td>Damage Reduction</td>
</tr>
<tr>
<td>Description</td>
<td>Text which is displayed in the editor UI under the form field and is used as a comment when source code is generated.</td>
<td>How much damage is reduced by the armor. Range from 0.0 (none) to 1.0 (all).</td>
</tr>
<tr>
<td>Data Type</td>
<td>Data type defines which values can be entered via the editor UI and what type class properties will have after source code generation.</td>
<td>Number</td>
</tr>
<tr>
<td>Reference Type</td>
<td>[DocumentReferenceList](Data%20Type%20Document%20Reference%20List).</td>
<td></td>
</tr>
<tr>
<td>Default Value</td>
<td>When new document is created the value is set to default. Also used when the element/field has no assigned value.</td>
<td>0.0</td>
</tr>
<tr>
<td>Uniqueness</td>
<td>Uniqueness and uniqueness area for the attribute's value. Uniqueness may be enforced locally (within the document) or globally, among every document of this entity.</td>
<td>None</td>
</tr>
<tr>
<td>Requirement</td>
<td>Restrictions for this attribute's value:<br />
Not Default: may not be equal to its default value.<br />
Not Empty: may not be empty</td>
<td>Not Empty</td>
</tr>
<tr>
<td>Size</td>
<td>Some data types ([Number](Data%20Type%20Number), [Integer](Data%20Type%20Integer) and [Text](Data%20Type%20Text)) require a field size value.</td>
<td>4</td>
</tr>
<tr>
<td>Specifications</td>
<td>Some data types ([Number](Data%20Type%20Number), [Single-choice List](Data%20Type%20Single%20Choice%20List), [Formula](Data%20Type%20Formula) ...) require additional settings and parameters. 
Format: <a href="https://en.wikipedia.org/wiki/Query_string#cite_note-6" class="external-link">HTTP Query String</a>.</td>
<td><br />
</td>
</tr>
</tbody>
</table>


# Naming restrictions

Name can contain only alphanumeric characters and 'underscore' symbol
(though it cannot begin with a number or an underscore).

The following names are reserved and cannot be used:

  - Collections

# Id Attribute

Every entity has an attribute 'Id' for identifying documents belonging
to this entity.  
'Id' must have comparable data type
([Date](Data%20Type%20Date), [Time](Data%20Type%20Time), [Logical](Data%20Type%20Logical),
[Number](Data%20Type%20Number), [Integer](Data%20Type%20Integer),
[Single-choice List](Data%20Type%20Single%20Choice%20List), or [Multiple-choice List](Data%20Type%20Multiple%20Choice%20List)), must have a 
'Not Empty' requirement and 'Unique' uniqueness.</span>

If 'Id Generator' value is set to anything other than 'None', 'Id' will be generated automatically.</span>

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