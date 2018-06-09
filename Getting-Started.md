Hi there, I see you're interested in SS14! This is the engine side of things. If you're looking at cool content like items and stuff, this is the wrong place to be! The actual content is in a separate repo [right here](https://github.com/space-wizards/space-station-14-content). This repo is still highly important, but it's not what most people will be looking for.

# Getting set up.

First you're gonna need some software:

* [Git](https://git-scm.com/) or one of the [many](https://www.sourcetreeapp.com/) [third-party](http://www.syntevo.com/smartgit/) [UIs](https://desktop.github.com/) that make it easier to use.
* [Python 3.5 or higher](https://www.python.org/). Make sure to install it into your PATH on Windows.
* [Mono](http://www.mono-project.com/):
  * On Linux or Windows, Mono **x64** 5.12
  * On macOS, the current Visual Studio channel (5.10)
* A way to compile the code, your options are (all free):
  * [Visual Studio 2017 **Community**](https://www.visualstudio.com/) on Windows. For a minimal install (Jesus it's large) you're gonna want the C# compiler, C# support, NuGet package manager, MSBuild and .NET 4.5.1 targeting components.
  * [Visual Studio for Mac](https://docs.microsoft.com/en-us/visualstudio/mac/) on macOS.
  * [MonoDevelop](http://www.monodevelop.com/) on Linux
  * Or if your hard drive is full or whatever, you can probably use Mono's command line compiler directly, but you'll have to be a bit tech savvy.
* [Godot 3.0.3rc3 **with Mono support**](https://godotengine.org/article/dev-snapshot-godot-3-0-3-rc-3).

The only (sane) way to download the repo is through Git. **Even if you already know Git, read the section about submodule setup. Seriously.**

If you want to contribute to this project then you need your workspace to begin with. Fork this project by hitting "Fork" button in a upper right corner. After that webpage will transfer you to page of your fork. If you chose to install a UI instead for Git directly you're on your own mostly, but search for some way to download or clone repos that takes in a URL. The URL can be shown by clicking "Clone or Download" button on your fork page. URL looks like this: `https://github.com/<your username>/space-station-14.git`

If you're using git without GUI, you're gonna use the terminal. It's damn easy. If you're on Windows it probably installed a program "Git Bash". If you're on a Mac just use the built in "Terminal" app and if you're on Linux... lad. Go into a nice directory to contain the project (like `~/Documents/Projects`) and run:

```
git clone https://github.com/<your username>/space-station-14.git
```

**Not done yet though!**

### Hook setup.

We have some custom git hooks and an automatic submodule updater (all of which are pretty unused right now).

Run `RUN_THIS.py` inside the repo with Python. Preferably from a terminal too. This should take a few seconds so if it instantly stops you probably aren't using Python 3.5+ or something.

And with that you're done on getting the code!

# Building & Running

So, because we use Godot for the client, the first thing you need to do is open Godot. Tell it to import the `SS14.Client.Godot` project in the engine. At the bottom of the window, hit "Build Project" under the "Mono" tab.

Now you can get on to compiling the client and server! Use your flavor of IDE to open the solution file `SpaceStation14.sln` and hit build somewhere. **Make sure you are compiling for x64, or the game won't run.**

To start the server, you want to launch `SS14.Server`, which you can do from your IDE. If you're using VS, it's probably being dumb and trying to start `SS14.Shared` with the big green run button. To fix that you need to right click the solution at the top of the solution explorer, hit properties and make sure the startup project is set to SS14.Server like so:

![](https://i.imgur.com/Zo0IqjI.png)

To run the client you have to run it through Godot. If the Godot editor is still open you can just hit run in the top right (or F5) and it should all start up. If you don't want to keep Godot open all the time you can directly launch it by invoking the executable like this: `path_to_godot_executable.exe --path C:/full/path/to/SS14.Client.Godot`

# Contributing to Development

* [Join us on Discord](https://discord.gg/t2jac3p) or join `irc.rizon.net#spacebus`. 
* Talk to current developers in IRC/Discord.
* Check out the [Waffle.io board](https://waffle.io/space-wizards/space-station-14) for current work and issues.
* Check [Module Descriptions](https://github.com/space-wizards/space-station-14/wiki/Module-Descriptions) to get an idea of what each module does.
* Reading through [Terms and Acronyms](https://github.com/space-wizards/space-station-14/wiki/Terms-and-Acronyms) will likely help you understand what is happening.
* Search for [TODOs](https://github.com/space-wizards/space-station-14/wiki/TODO-Task-List) in the code.
* Check out [SonarCloud](https://sonarcloud.io/dashboard?id=ss14) and see what it's complaining about.
* Development is still in the early stages, there are few set-in-stone procedures and none worth immortalizing on this page. 

Right now the most important thing is keeping our momentum up. If you can make any progress on the game that is great.