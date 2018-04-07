Hi there, I see you're interested in SS14! This is the engine side of things. If you're looking at cool content like items and stuff, this is the wrong place to be! The actual content is in a separate repo [right here](https://github.com/space-wizards/space-station-14-content). This repo is still highly important, but it's not what most people will be looking for.

# Getting set up.

First you're gonna need some software:

* [Git](https://git-scm.com/) or one of the [many](https://www.sourcetreeapp.com/) [third-party](http://www.syntevo.com/smartgit/) [UIs](https://desktop.github.com/) that make it easier to use.
* [Python 3.5 or higher](https://www.python.org/).
* A way to compile the code, your options are (all free):
  * [Visual Studio 2017 **Community**](https://www.visualstudio.com/) on Windows. For a minimal install (Jesus it's large) you're gonna want the C# compiler, C# support, NuGet package manager, MSBuild and .NET 4.5.1 targeting components.
  * [Visual Studio for Mac](https://docs.microsoft.com/en-us/visualstudio/mac/) on MacOS.
  * [MonoDevelop](http://www.monodevelop.com/) on Linux
  * Or if you want the lightweight option you can probably install [Mono](http://www.mono-project.com/) directly on all of those and use the command line.
* Godot 3 **with Mono support**. Official 3.0.1 is enough, but there's mono sync issues you might have. I recommend our own personal copy of Godot 3.1:
  * [Windows](https://builds.spacestation14.io/ss14_builds/Godot_Windows.zip)
  * macOS: bug me to finish this when I'm not behind a 2008 Macbook Pro.
  * Linux: If somebody using Linux as a daily driver would like to help me set this up, contact me on Discord/IRC.

The only (sane) way to download the repo is through Git. **Even if you already know Git, read the section about submodule setup. Seriously.**

If you want to contribute to this project then you need your workspace to begin with. Fork this project by hitting "Fork" button in a upper right corner. After that webpage will transfer you to page of your fork. If you chose to install a UI instead of Git directly you're on your own mostly, but search for some way to download or clone repos that takes in a URL. The URL can be shown by clicking "Clone or Download" button on your fork page. URL looks like this: `https://github.com/<your username>/space-station-14.git`

If you're using git without GUI, you're gonna use the terminal. It's damn easy. If you're on Windows it probably installed a program "Git Bash". If you're on a Mac just use the built in "Terminal" app and if you're on Linux... you got this. Go into a nice directory to contain the project (like `~/Documents/Projects`) and run:

```
git clone https://github.com/space-wizards/space-station-14.git
```

**Not done yet though!**

### Submodule Setup

Because it's 2017 and Git submodules are still useless without extra tooling, you still need to do one last thing:

Run `RUN_THIS.py` inside the repo with Python. Preferably from a terminal too. This should take a few seconds so if it instantly stops you probably aren't using Python 3.5+ or something.

And with that you're done on getting the code!

# Building & Running

So, because we use Godot for the code, the first thing you need to do is open Godot, and tell it to import the `SS14.Client.Godot` project in the engine. At the bottom of the window, hit "Build Solution" under the "Mono" tab.

Now you can get on to compiling the client and server! Use your flavor of IDE to open the solution file `SpaceStation14.sln` (`SpaceStation14Content.sln` if you're working with the content repo) and hit build somewhere. If you have a fresh install of Visual Studio, ensure the platform you're compiling for is set to `x64`.

To start the server, you want to launch `SS14.Server`, which you can do from your IDE. If you're using VS, it's probably being dumb and trying to start `SS14.Shared` with the big green run button. To fix that you need to right click the solution at the top of the solution explorer, hit properties and make sure the startup project is set to SS14.Server like so:
![](https://i.imgur.com/Zo0IqjI.png)

To run the client you have to run it through Godot. If the Godot editor is still open you can just hit run in the top right (or F5) and it should all start up. If you don't want to keep Godot open all the time you can directly launch it by invoking the executable like this: `godot.windows.tools.64.mono.exe --path C:/full/path/to/SS14.Client.Godot`

# Contributing to Development

* [Join us on Discord](https://discord.gg/t2jac3p) or join `irc.rizon.net#spacebus`. 
* Talk to current developers in IRC/Discord.
* Check out the [Waffle.io board](https://waffle.io/space-wizards/space-station-14) for current work and issues.
* Check [Module Descriptions](https://github.com/space-wizards/space-station-14/wiki/Module-Descriptions) to get an idea of what each module does.
* Reading through [Terms and Acronyms](https://github.com/space-wizards/space-station-14/wiki/Terms-and-Acronyms) will likely help you understand what is happening.
* Search for [TODOs](https://github.com/space-wizards/space-station-14/wiki/TODO-Task-List) in the code.
* Check out [SonarQube](https://sonarcloud.io/dashboard?id=ss14) and see what it's complaining about.
* Development is still in the early stages, there are few set-in-stone procedures and none worth immortalizing on this page. 

Right now the most important thing is keeping our momentum up. If you can make any progress on the game that is great.