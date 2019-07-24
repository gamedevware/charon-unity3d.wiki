<div id="page">

<div id="main" class="aui-page-panel">

<div id="main-header">

<div id="breadcrumb-section">

1.  <span>[Charon](index.html)</span>
2.  <span>[Documentation](65573.html)</span>
3.  <span>[Additional features](1736720.html)</span>

</div>

# <span id="title-text"> Command Line Interface (CLI) </span>

</div>

<div id="content" class="view">

<div class="page-metadata">

Created by <span class="author"> Denis Zykov</span>, last modified on
Apr 18, 2018

</div>

<div id="main-content" class="wiki-content group">

# Basics

<div class="confluence-information-macro confluence-information-macro-warning">

<span class="aui-icon aui-icon-small aui-iconfont-error confluence-information-macro-icon"></span>

<div class="confluence-information-macro-body">

**Linux** and **Mac OS X** users can only use Charon.exe with **Mono**.
Read [Requirements](1277984.html) for more information.

</div>

</div>

To run command terminal in Windows you need to run **cmd.exe** or
[Command Prompt](https://en.wikipedia.org/wiki/Cmd.exe) application from
**Start** menu. In Mac OS X you need to run
[Terminal](https://en.wikipedia.org/wiki/Terminal_\(macOS\)) application
from **Spotlight**.

Game data editor can use various commands to access or alter game data.
Commands have the following syntax:

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` syntaxhighlighter-pre
Charon.exe COMMAND --parameterName1 value1
```

</div>

</div>

Parameters can have more than one value. Use space to separate values.

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` syntaxhighlighter-pre
Charon.exe COMMAND --fruits banana orange "green apple" mango
```

</div>

</div>

If your value contains a space, put it inside the quotation marks.
Escape characters and other rules depend on the OS you are running.

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` syntaxhighlighter-pre
Charon.exe COMMAND --path "c:\my application\my path.txt"
```

</div>

</div>

Some commands will work without a value (e.g. flag)

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` syntaxhighlighter-pre
Charon.exe COMMAND --allHandsOnDeck
```

</div>

</div>

# Standard parameters

<div class="table-wrap">

<table>
<thead>
<tr class="header">
<th><p>Parameter</p></th>
<th><p>Type</p></th>
<th><p>Description</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><pre><code>verbose</code></pre></td>
<td><p>Flag</p></td>
<td><p>Flag, indicating that appliсation should use detailed logs. Used for debugging.</p></td>
</tr>
<tr class="even">
<td><pre><code>noPrompt</code></pre></td>
<td><p>Flag</p></td>
<td><p>Flag, restricting requests for user input. Some applications must run in a <a href="https://en.wikipedia.org/wiki/Interactive_computing" class="external-link">non-interactive</a> mode (e.g. automatization scripts).</p></td>
</tr>
<tr class="odd">
<td><pre><code>resetPrefs</code></pre></td>
<td><p>Flag</p></td>
<td><p>Flag, indicating that all user preferences must be reset on launch. Used to fix issues with incorrect application settings.</p></td>
</tr>
</tbody>
</table>

</div>

# Environment variables

<div class="table-wrap">

<table>
<thead>
<tr class="header">
<th><span>Parameter</span></th>
<th><span>Type</span></th>
<th><span>Description</span></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><pre><code>CHARON_APP_DATA</code></pre></td>
<td><p>directory</p></td>
<td><p>Overrides path to user settings and logs. Default:<br />
Windows: C:\Users\&lt;user&gt;\AppData\Roaming\Charon\<br />
OSx: /Users/&lt;user&gt;/.config/Charon<br />
Linux: /home/&lt;user&gt;/.config/Charon</p></td>
</tr>
<tr class="even">
<td><pre><code>CHARON_SERVER</code></pre></td>
<td><p>URL</p></td>
<td><p>Overrides version update server URL.</p></td>
</tr>
<tr class="odd">
<td><pre><code>CHARON_LANGUAGE</code></pre></td>
<td><p>string</p></td>
<td><p>Overrides UI language selection.</p></td>
</tr>
</tbody>
</table>

</div>

# URL input/output parameters

Some command
[URL](https://en.wikipedia.org/wiki/Uniform_Resource_Identifier) as
input/output parameter. Table below show behavior of URL parameters for
difference schemes:

<div class="table-wrap">

| Scheme    | Input parameter             | Output parameter                                        |
| --------- | --------------------------- | ------------------------------------------------------- |
| HTTP\[S\] | A GET request will be sent  | A POST request with body containing output will be sent |
| FTP       | A RETR command will be sent | A STOR command with output content will be sent         |
| FILE      | File will be read           | File will be written                                    |

</div>

Any authentication data could be passed in *user* part of
[URL](https://en.wikipedia.org/wiki/Uniform_Resource_Identifier).

# Supported commands

  - [Starting in standalone mode](1736759.html)
  - [Exporting data](1277978.html)
  - [Importing data](1737033.html)
  - [Exporting localizable data](1737312.html)
  - [Importing localizable data](1737314.html)
  - [Getting localization language list](1737322.html)
  - [Backing up](1737035.html)
  - [Restoring from backup](1737037.html)
  - [Checking for errors](1737039.html)
  - [Generating source code (C\#)](1737041.html)
  - [Exporting code generation templates](1737056.html)
  - [Creating documents](1737043.html)
  - [Editing documents](1737045.html)
  - [Deleting documents](1737047.html)
  - [Finding documents](1737049.html)
  - [Checking game data file version](1737051.html)
  - [Checking application version](1737054.html)
  - [Report a bug](1737071.html)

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
