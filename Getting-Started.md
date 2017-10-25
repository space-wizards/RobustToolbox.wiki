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

First you need to build the resource pack. To do this you need to run the Python script `buildResourcePack.py` with Python. **Note that it only works on Windows.** If you're not on Windows, ask on Discord or IRC for a built version of the pack. We're working on phasing this step out but it's not easy.

Now you can get on to compiling the client and server! Use your flavor of IDE to open the solution file `SpaceStation14.sln` and hit build somewhere. If you have a fresh install of Visual Studio, ensure the "Active Solution Platform" is set to `x86` under Build -> Configuration Manager. Now, all IDEs have a quick and easy run button but the problem is that you need to run *both* the client and server, so you need to run one of those manually.

To run them, you can just run `runclient.bat` and `runserver.bat` on Windows in the main project root. If you're on other operating systems, open a terminal and run `mono SS14.Client.exe` and `mono SS14.Server.exe` inside `bin/Client` and `bin/Server` respectively. Everything *should* work. 

# Contributing to Development

* Join `irc.rizon.net#spacebus` or [join us on Discord](https://discord.gg/t2jac3p). 
* Talk to current developers in IRC/Discord.
* Check out the [Waffle.io board](https://waffle.io/space-wizards/space-station-14) for current work and issues.
* Check [Module Descriptions](https://github.com/space-wizards/space-station-14/wiki/Module-Descriptions) to get an idea of what each module does.
* Reading through [Terms and Acronyms](https://github.com/space-wizards/space-station-14/wiki/Terms-and-Acronyms) will likely help you understand what is happening.
* Search for [TODOs](https://github.com/space-wizards/space-station-14/wiki/TODO-Task-List) in the code.
* Check out [SonarQube](https://sonarqube.com/dashboard?id=ss14) and see what it's complaining about.
* Development is still in the early stages, there are few set-in-stone procedures and none worth immortalizing on this page. 

Right now the most important thing is keeping our momentum up. If you can make any progress on the game that is great.