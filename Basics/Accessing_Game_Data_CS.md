<div id="page">

<div id="main" class="aui-page-panel">

<div id="main-header">

<div id="breadcrumb-section">

1.  <span>[Charon](index.html)</span>
2.  <span>[Documentation](65573.html)</span>
3.  <span>[Basics](1736715.html)</span>

</div>

# <span id="title-text"> Accessing game data (C\#) </span>

</div>

<div id="content" class="view">

<div class="page-metadata">

Created by <span class="author"> Denis Zykov</span>, last modified on
Sep 07, 2017

</div>

<div id="main-content" class="wiki-content group">

Accessing game data from source code is possible by using [pregenerated
API
classes](https://gamedevware.com/docs/pages/viewpage.action?pageId=1277970). 

We will use standard names in this example. You can set up your own
class names before generation.

**GameData** - API class

**Document** - base class for all entities

**Character** -
[entity](https://gamedevware.com/docs/pages/viewpage.action?pageId=1736973)
that describes game characters

  - **Id** - character's numerical identifier
  - **Name** - character's unique name

**LootSettings** - entity containing loot settings

  - **ResetTime** - loot reset period
  - **RewardFormula** - formula for calculating reward

# Loading data

The following C\# code creates API class and loads your data.

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` syntaxhighlighter-pre
var fileStream = File.OpenRead("gamedata.json");
var gameData = new GameData(fileStream, GameData.Format.Json);
```

</div>

</div>

The loaded data is **read-only**.

# Accessing documents

You can access your documents as a list:

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` syntaxhighlighter-pre
var characters = gameData.GetCharacters() // -> ReadOnlyList<Character>
var characters = gameData.GetCharacters(onlyRoot: true) // -> ReadOnlyList<Character>
```

</div>

</div>

Or you can access specific documents by their Id or 'unique' fields:

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` syntaxhighlighter-pre
var character = gameData.GetCharacter(characterId); // -> Character
var character = gameData.GetCharacterByName(characterName); // -> Character
```

</div>

</div>

*Settings* entities are accessed by name:

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` syntaxhighlighter-pre
var resetTime = gameData.LootSettings.ResetTime; // -> TimeSpan
```

</div>

</div>

<span style="font-size: 24.0px;">Formulas</span>

Formulas are executed with *Invoke* method:

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` syntaxhighlighter-pre
var reward = gameData.LootSettings.RewardFormula.Invoke()  // -> int
```

</div>

</div>

Formula parameters are passed as common arguments of method.

# GameData methods and properties

<div class="table-wrap">

<table>
<thead>
<tr class="header">
<th><p>Method</p></th>
<th><p>Type</p></th>
<th><p>Description</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><pre><code>SupportedLanguages</code></pre></td>
<td><pre><code>ReadOnlyCollection&lt;string&gt;</code></pre></td>
<td><p>The list of supported localizations. Must contain at least one.</p></td>
</tr>
<tr class="even">
<td><pre><code>SetLanguage(string language)</code></pre></td>
<td><pre><code>void</code></pre></td>
<td><p>Set current localization for every localized string within game data.</p>
<p>LocalizedString.Value returns either a string from current localization, or empty string if localization is missing.</p></td>
</tr>
<tr class="odd">
<td><pre><code>ApplyVisitor(Visitor visitor)</code></pre></td>
<td><pre><code>void</code></pre></td>
<td><p><span class="inline-comment-marker" data-ref="ee9867a1-8ab0-4a8c-8f00-f3dda3c5c48a">Go through whole document hierarchy</span> using the supplied <a href="https://en.wikipedia.org/wiki/Visitor_pattern" class="external-link">Visitor</a>.</p></td>
</tr>
<tr class="even">
<td><pre><code>GetAllDocuments</code></pre></td>
<td><pre><code>IEnumerable&lt;Document&gt;</code></pre></td>
<td><p><span>Get iterator for all documents.</span></p></td>
</tr>
<tr class="odd">
<td><pre><code>partial OnBeforeInitialize()</code></pre></td>
<td><pre><code>void</code></pre></td>
<td><p>Extension point for 'partial' class. Called after loading the data into lists and dictionaries and before processing references and marking documents <em>read-only</em>.</p></td>
</tr>
<tr class="even">
<td><pre><code>partial OnInitialize()</code></pre></td>
<td><pre><code>void</code></pre></td>
<td><p>Extension point for 'partial' class. Called after loading and prepping all data.</p></td>
</tr>
</tbody>
</table>

</div>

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
