*Charon* is a .NET application built for .NET Framework 4.5 and tested
for compatibility with Mono 4.8.1.

It requires only a .NET runtime (or Mono), and OS access rights:

  - [non-sandboxed environment](https://msdn.microsoft.com/en-us/library/5ba4k1c5\(v=vs.110\).aspx)
    for .NET (for example, launching from network share will cause
    security-related errors).
  - read/write access to a file specified in a *dataBase* parameter.
  - read/write access to *%APPDATA%/Charon* (Windows) and
    *\~/Library/Application Support/Charon* (OSX).
  - (in SERVE mode) bind/accept access to a specified IP port and the
    next port to it (port number +1);

# Unity

To use the Unity asset you need Unity version 5.4 or later. You
can download
[asset](https://www.assetstore.unity3d.com/#!/content/95117) from Asset
Store.  

Depending on your OS (look below), you might also need to install .NET
Framework or Mono.

You can examine your current .NET Framework or Mono version by selecting
**Tools** → **Charon** → **Troubleshooting** → **Check Runtime Version
...** in Unity menu.

# Windows

*Charon*, both standalone and Unity asset, requires [.NET
Framework 4.5](https://www.microsoft.com/en-US/download/details.aspx?id=30653)
or later to run.

You can also use
[Mono](http://www.mono-project.com/download/#download-win) **4.8.1** or later.
Additional information about using Mono:

  - [Install Mono on
    Windows](http://www.mono-project.com/docs/getting-started/install/windows/)
  - [Guide:Running Mono
    Applications](http://www.mono-project.com/archived/guiderunning_mono_applications/#basic-usage)

**Running with Mono**

```
mono.exe "<path-to-charon>/Charon.exe" SERVE --dataBase "<path-to-gamedata>/gamedata.json" --port 43210 --launchDefaultBrowser
# common path to mono.exe is "C:\mono\bin" or "C:\Program Files (x86)\Mono\bin"
```

**Running with .NET**

```
"<path-to-charon>/Charon.exe" SERVE --dataBase "<path-to-gamedata>/gamedata.json" --port 43210 --launchDefaultBrowser
```

# Mac OS X

*Charon*, both standalone and Unity asset, requires
[Mono](https://www.mono-project.com/download/stable/#download-mac) version between [4.8.1](https://download.mono-project.com/archive/4.8.1/macos-10-universal/MonoFramework-MDK-4.8.1.macos10.xamarin.universal.pkg) and [5.20](https://download.mono-project.com/archive/5.20.0/macos-10-universal/MonoFramework-MDK-5.20.0.244.macos10.xamarin.universal.pkg)
to run. Additional information about using Mono:

  - [Install Mono on Mac OS
    X](http://www.mono-project.com/docs/getting-started/install/mac/)
  - [Guide:Running Mono
    Applications](http://www.mono-project.com/archived/guiderunning_mono_applications/#basic-usage)

**Example**

```
/Library/Frameworks/Mono.framework/Commands/mono "<path-to-charon>/Charon.exe" SERVE --dataBase "<path-to-gamedata>/gamedata.json" --port 43210 --launchDefaultBrowser
```

# Linux

Standalone version of *Charon* requires
[Mono](https://www.mono-project.com/download/stable/#download-lin) version between **4.8.1**
and **5.20** to run.  Additional information about using Mono:

  - [Install Mono on
    Linux](http://www.mono-project.com/docs/getting-started/install/linux/)
  - [Guide:Running Mono
    Applications](http://www.mono-project.com/archived/guiderunning_mono_applications/#basic-usage)

**Example**

```
/usr/bin/mono "<path-to-charon>/Charon.exe" SERVE --dataBase "<path-to-gamedata>/gamedata.json" --port 43210 --launchDefaultBrowser
```
