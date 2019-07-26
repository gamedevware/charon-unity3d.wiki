Accessing game data from source code is possible by using [pregenerated API classes](Generating%20Source%20Code%20C%23). 

We will use standard names in this example. You can set up your own
class names before generation.

**GameData** - API class

**Document** - base class for all entities

**Character** - [entity](Entity) that describes game characters

  - **Id** - character's numerical identifier
  - **Name** - character's unique name

**LootSettings** - entity containing loot settings

  - **ResetTime** - loot reset period
  - **RewardFormula** - formula for calculating reward

## Loading data

The following C\# code creates API class and loads your data.

```cs
var fileStream = File.OpenRead("gamedata.json");
var gameData = new GameData(fileStream, GameData.Format.Json);
```

The loaded data is **read-only**.

## Accessing documents

You can access your documents as a list:

```cs
var characters = gameData.GetCharacters() // -> ReadOnlyList<Character>
var characters = gameData.GetCharacters(onlyRoot: true) // -> ReadOnlyList<Character>
```

Or you can access specific documents by their Id or 'unique' fields:

```cs
var character = gameData.GetCharacter(characterId); // -> Character
var character = gameData.GetCharacterByName(characterName); // -> Character
```

*Settings* entities are accessed by name:

```cs
var resetTime = gameData.LootSettings.ResetTime; // -> TimeSpan
```

## Formulas

Formulas are executed with *Invoke* method:

```cs
var reward = gameData.LootSettings.RewardFormula.Invoke()  // -> int
```

Formula parameters are passed as common arguments of method.

## GameData methods and properties

<table>
<thead>
<tr>
<th>Method</th>
<th>Type</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>SupportedLanguages</td>
<td>ReadOnlyCollection&lt;string&gt;</td>
<td>The list of supported localizations. Must contain at least one.</td>
</tr>
<tr>
<td>SetLanguage(string language)</td>
<td>void</td>
<td>Set current localization for every localized string within game data. 
LocalizedString.Value returns either a string from current localization, or empty string if localization is missing.</td>
</tr>
<tr>
<td>ApplyVisitor(Visitor visitor)</td>
<td>void</td>
<td>Go through whole document hierarchy using the supplied <a href="https://en.wikipedia.org/wiki/Visitor_pattern" class="external-link">Visitor</a>.</td>
</tr>
<tr>
<td>GetAllDocuments</td>
<td>IEnumerable&lt;Document&gt;</td>
<td><span>Get iterator for all documents.</span></td>
</tr>
<tr>
<td>partial OnBeforeInitialize()</td>
<td>void</td>
<td>Extension point for 'partial' class. Called after loading the data into lists and dictionaries and before processing references and marking documents <em>read-only</em>.</td>
</tr>
<tr>
<td>partial OnInitialize()</td>
<td>void</td>
<td>Extension point for 'partial' class. Called after loading and prepping all data.</td>
</tr>
</tbody>
</table>