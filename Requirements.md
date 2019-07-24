<div id="page">

<div id="main" class="aui-page-panel">

<div id="main-header">

<div id="breadcrumb-section">

1.  <span>[Charon](index.html)</span>
2.  <span>[Documentation](65573.html)</span>

</div>

# <span id="title-text"> Requirements </span>

</div>

<div id="content" class="view">

<div class="page-metadata">

Created by <span class="author"> Denis Zykov</span>, last modified on
Apr 27, 2018

</div>

<div id="main-content" class="wiki-content group">

*Charon* is a .NET application built for .NET Framework 4.5 and tested
for compatibility with Mono 4.6.

It requires only a .NET runtime (or Mono), and OS access rights:

  - [non-sandboxed
    environment](https://msdn.microsoft.com/en-us/library/5ba4k1c5\(v=vs.110\).aspx)
    for .NET (for example, launching from network folder will cause
    performance issues).
  - read/write access to a file specified in a *dataBase* parameter.
  - read/write access to *%APPDATA%/Charon* (Windows) and
    *\~/Library/Application Support/Charon* (OSX).
  - (in SERVE mode) bind/accept access to a specified IP port and the
    next port to it (port number +1);

# Unity

<span id="id-Requirements-Unity" class="confluence-anchor-link"></span>

To use the Unity asset <span>you need Unity version 5.4 or later. You
can download
[asset](https://www.assetstore.unity3d.com/#!/content/95117) from Asset
Store.  
</span>

Depending on your OS (look below), you might also need to install .NET
Framework or Mono.

You can examine your current .NET Framework or Mono version by selecting
**Tools** → **Charon **→ **Troubleshooting** → **Check Runtime Version
...** in Unity menu.

# Windows

<span id="id-Requirements-Windows" class="confluence-anchor-link"></span>

*Charon*<span>, both standalone and Unity asset, requires </span>[.NET
Framework 4.5](https://www.microsoft.com/en-US/download/details.aspx?id=30653)<span>
or later to run.</span>

You can also use
[Mono 4.6](http://www.mono-project.com/download/#download-win) or later.
Additional information about using Mono:

  - [Install Mono on
    Windows](http://www.mono-project.com/docs/getting-started/install/windows/)
  - [Guide:Running Mono
    Applications](http://www.mono-project.com/archived/guiderunning_mono_applications/#basic-usage)

  

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;">

**Running with Mono**

</div>

<div class="codeContent panelContent pdl">

``` syntaxhighlighter-pre
mono.exe "<path-to-charon>/Charon.exe" SERVE --dataBase "<path-to-gamedata>/gamedata.json" --port 43210 --launchDefaultBrowser
# common path to mono.exe is "C:\mono\bin" либо "C:\Program Files (x86)\Mono\bin"
```

</div>

</div>

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;">

**Running with .NET**

</div>

<div class="codeContent panelContent pdl">

``` syntaxhighlighter-pre
"<path-to-charon>/Charon.exe" SERVE --dataBase "<path-to-gamedata>/gamedata.json" --port 43210 --launchDefaultBrowser
```

</div>

</div>

# Mac OS X

<span id="id-Requirements-OSX" class="confluence-anchor-link"></span>

*Charon*, both standalone and Unity asset, requires
[Mono 4.6](http://www.mono-project.com/download/#download-win) or later
to run.  Additional information about using Mono:

  - [Install Mono on Mac OS
    X](http://www.mono-project.com/docs/getting-started/install/mac/)
  - [Guide:Running Mono
    Applications](http://www.mono-project.com/archived/guiderunning_mono_applications/#basic-usage)

  

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;">

**Example**

</div>

<div class="codeContent panelContent pdl">

``` syntaxhighlighter-pre
/Library/Frameworks/Mono.framework/Commands/mono "<path-to-charon>/Charon.exe" SERVE --dataBase "<path-to-gamedata>/gamedata.json" --port 43210 --launchDefaultBrowser
```

</div>

</div>

# Linux

<span id="id-Requirements-Linux" class="confluence-anchor-link"></span>

Standalone version of *Charon*<span> requires
</span>[Mono 4.6](http://www.mono-project.com/download/#download-win)<span>
or later to run.  Additional information about using Mono:</span>

  - [Install Mono on
    Linux](http://www.mono-project.com/docs/getting-started/install/linux/)
  - [Guide:Running Mono
    Applications](http://www.mono-project.com/archived/guiderunning_mono_applications/#basic-usage)

  

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;">

**Example**

</div>

<div class="codeContent panelContent pdl">

``` syntaxhighlighter-pre
/usr/bin/mono "<path-to-charon>/Charon.exe" SERVE --dataBase "<path-to-gamedata>/gamedata.json" --port 43210 --launchDefaultBrowser
```

</div>

</div>

  

``` 
```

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
