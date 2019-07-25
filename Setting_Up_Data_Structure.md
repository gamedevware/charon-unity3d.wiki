<div id="page">

<div id="main" class="aui-page-panel">

<div id="main-header">

<div id="breadcrumb-section">

1.  <span>[Charon](index.html)</span>
2.  <span>[Documentation](65573.html)</span>
3.  <span>[Basics](1736715.html)</span>

</div>

# <span id="title-text"> Setting up data structure </span>

</div>

<div id="content" class="view">

<div class="page-metadata">

Created by <span class="author"> Denis Zykov</span>, last modified on
Jun 29, 2017

</div>

<div id="main-content" class="wiki-content group">

The editor structures data as documents consisting of elements, each
having a name and a value. Values can be either numerical or string.
Other documents maybe be used as values as well.

Each document's structure an purpose are described by another special
document called
[Entity](https://gamedevware.com/pages/viewpage.action%253fpageId=1736973).
Each entity consists of
[attributes](https://gamedevware.com/pages/viewpage.action%253fpageId=1736977)
and additional parameters.

Data-describing data is called *metadata*. For now you will need to
reload your editor page each time metadata changes (we will fix this in
the following updates).

For example: if you need to store information about game characters, you
create [an
entity](https://gamedevware.com/pages/viewpage.action%253fpageId=1736973)
named **Character** and use attributes **Name**, **Gender** to describe
which parameters your characters will have.

# Creating

  

<div id="expander-1856209001" class="expand-container">

<div id="expander-control-1856209001" class="expand-control">

<span class="expand-control-icon">![](images/icons/grey_arrow_down.png)</span><span class="expand-control-text">Click
here to view...</span>

</div>

<div id="expander-content-1856209001" class="expand-content">

<span class="confluence-embedded-file-wrapper">![](attachments/1277968/9437206.gif)</span>

</div>

</div>

# Editing

You can change both contents and structure of any entity.

Still, there are some limitations:

  - *ID Generator* value can only be changed to *None*.

<!-- end list -->

  - You **cannot** change attribute *data type* **to**
    [Document](https://gamedevware.com/docs/pages/viewpage.action?pageId=1736845),
    [DocumentList](https://gamedevware.com/docs/pages/viewpage.action?pageId=1736848),
    [DocumentReference](https://gamedevware.com/docs/pages/viewpage.action?pageId=1736850),
    [ReferenceList](https://gamedevware.com/docs/pages/viewpage.action?pageId=1736852),
    and
    [Formula](https://gamedevware.com/docs/pages/viewpage.action?pageId=1736854).

<!-- end list -->

  - You **cannot** change attribute *data type* **from**
    [Document](https://gamedevware.com/docs/pages/viewpage.action?pageId=1736845),
    [DocumentList](https://gamedevware.com/docs/pages/viewpage.action?pageId=1736848),
    [Reference](https://gamedevware.com/docs/pages/viewpage.action?pageId=1736850),
    [ReferenceList](https://gamedevware.com/docs/pages/viewpage.action?pageId=1736852),
    [Formula](https://gamedevware.com/docs/pages/viewpage.action?pageId=1736854),
    and
    [LocalizedText](https://gamedevware.com/docs/pages/viewpage.action?pageId=1736833).

  

<div id="expander-2079954011" class="expand-container">

<div id="expander-control-2079954011" class="expand-control">

<span class="expand-control-icon">![](images/icons/grey_arrow_down.png)</span><span class="expand-control-text">Click
here to view...</span>

</div>

<div id="expander-content-2079954011" class="expand-content">

<span class="confluence-embedded-file-wrapper">![](attachments/1277968/9437208.gif)</span>

</div>

</div>

# Deleting

You can delete an entity if it isn't being linked to other entities by
[Document](https://gamedevware.com/docs/pages/viewpage.action?pageId=1736845),
[DocumentList](https://gamedevware.com/docs/pages/viewpage.action?pageId=1736848),
[Reference](https://gamedevware.com/docs/pages/viewpage.action?pageId=1736850),
and
[ReferenceList](https://gamedevware.com/docs/pages/viewpage.action?pageId=1736852)
attributes.

  

<div id="expander-1194057680" class="expand-container">

<div id="expander-control-1194057680" class="expand-control">

<span class="expand-control-icon">![](images/icons/grey_arrow_down.png)</span><span class="expand-control-text">Click
here to view...</span>

</div>

<div id="expander-content-1194057680" class="expand-content">

<span class="confluence-embedded-file-wrapper">![](attachments/1277968/9437209.gif)</span>

</div>

</div>

# Technical entities

The following entities belong to the system and can be neither edited
nor deleted:

  - Entity
  - Attribute
  - ProjectSettings

# Related pages

<div class="error">

Error rendering macro 'sv-contentbylabel' : null

</div>

  

</div>

<div class="pageSection group">

<div class="pageSectionHeader">

## Attachments:

</div>

<div class="greybox" data-align="left">

![](images/icons/bullet_blue.gif)
[image2017-1-19\_17-7-50.png](attachments/1277968/1736803.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[NPr8b\[1\]](attachments/1277968/1736804) (application/octet-stream)  
![](images/icons/bullet_blue.gif)
[image2017-1-19\_17-10-30.png](attachments/1277968/1736805.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2017-1-19\_17-10-45.png](attachments/1277968/1736806.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2017-1-19\_17-10-52.png](attachments/1277968/1736807.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2017-1-19\_17-12-46.png](attachments/1277968/1736808.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2017-1-19\_17-13-55.png](attachments/1277968/1736809.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[standalone\_create\_entity.gif](attachments/1277968/9437206.gif)
(image/gif)  
![](images/icons/bullet_blue.gif)
[standalone\_edit\_entity.gif](attachments/1277968/9437208.gif)
(image/gif)  
![](images/icons/bullet_blue.gif)
[standalone\_delete\_entity.gif](attachments/1277968/9437209.gif)
(image/gif)  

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
