Entity describes [document](Document) structure and behavior.

It has to have a unique name and a set of [attributes](Attribute) describing the document elements.

## Entity parameters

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
<td>Technical name which is used to refer to the entity by the system and becomes class name when source code is generated. Also used as a document collection name when saving to file. Use of singular nouns is recommended.</td>
<td>CraftingBlueprint</td>
</tr>
<tr>
<td>Display Name</td>
<td>Text which is displayed in the editor UI as a name for the entity or the entity's document collection.</td>
<td>Item Blueprint</td>
</tr>
<tr>
<td>Description</td>
<td>Text which is displayed in the editor UI and becomes a comment when source code is generated.</td>
<td>This is a blueprint of an item.</td>
</tr>
<tr>
<td>Group</td>
<td>Name of a group of entities. You can assign entities into groups for better visual sorting in the editor.</td>
<td>Crafting</td>
</tr>
<tr>
<td>Id Generator</td>
<td>Type of an ID Generator for this entity's documents. User has to manually enter document ID if this value is unassigned.</td>
<td><br />
</td>
</tr>
<tr>
<td>Specifications</td>
<td>Additional parameters which are accessed during source code generation or via the editor.
Format: <a href="https://en.wikipedia.org/wiki/Query_string#cite_note-6" class="external-link">HTTP Query String</a>.</td>
<td><br />
</td>
</tr>
<tr>
<td>Attributes</td>
<td>A list of the attributes belonging to the entity and used to describe the entity's document structure.</td>
<td><br />
</td>
</tr>
</tbody>
</table>

</div>

## Naming restrictions

Name can contain only alphanumeric characters and 'underscore' symbol
(though it cannot begin with a number or an underscore).

The following names are reserved and cannot be used:

  - Collections
  - Id
  - Entity
  - Attribute
  - ProjectSettings

## Entity types

While describing an entity, you can specify its type:

  - Settings - The entity is a setting or a parameter, and only one
    instance of it will ever exist. This will affect how it is treated
    by the data editor and source code generator.
  - Component - This entity is a component of a parent entity and will
    always belong to it. Such entities will not be displayed in the
    entity list (left side) in the data editor.
