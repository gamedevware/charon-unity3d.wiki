The editor structures data as documents consisting of elements, each
having a name and a value. Values can be either numerical or string.
Other documents maybe be used as values as well.

Each document's structure an purpose are described by another special
document called
[Entity](Entity).
Each entity consists of
[attributes](Attribute)
and additional parameters.

Data-describing data is called *metadata*. For now you will need to
reload your editor page each time metadata changes (we will fix this in
the following updates).

For example: if you need to store information about game characters, you
create [an entity](Entity).
named **Character** and use attributes **Name**, **Gender** to describe
which parameters your characters will have.

## Creating

<details>
  <summary>Click here to view ...</summary>
  
  ![](attachments/1277968/9437206.gif)
</details>


## Editing

You can change both contents and structure of any entity.

Still, there are some limitations:

  - *ID Generator* value can only be changed to *None*.

  - You **cannot** change attribute *data type* **to**
    [Document](Data%20Type%20Document),
    [DocumentList](Data%20Type%20Document%20List),
    [Document Reference](Data%20Type%20Document%20Reference),
    [Document Reference List](Data%20Type%20Document%20Reference%20List),
    and
    [Formula](Data%20Type%20Formula).

  - You **cannot** change attribute *data type* **from**
    [Document](Data%20Type%20Document),
    [DocumentList](Data%20Type%20Document%20List),
    [Document Reference](Data%20Type%20Document%20Reference),
    [Document Reference List](Data%20Type%20Document%20Reference%20List),
    [Formula](Data%20Type%20Formula) and
    [LocalizedText](Data%20Type%20Localizable%20Text).

  
<details>
  <summary>Click here to view ...</summary>
  
  ![](attachments/1277968/9437208.gif)
</details>

## Deleting

You can delete an entity if it isn't being linked to other entities by
[Document](Data%20Type%20Document),
[DocumentList](Data%20Type%20Document%20List),
[Document Reference](Data%20Type%20Document%20Reference),
[Document Reference List](Data%20Type%20Document%20Reference%20List) and 
[Document Reference List](Data%20Type%20Document%20Reference%20List) attributes.

<details>
  <summary>Click here to view ...</summary>
  
  ![](attachments/1277968/9437209.gif)
</details>


### Technical entities

The following entities belong to the system and can be neither edited
nor deleted:

  - Entity
  - Attribute
  - ProjectSettings