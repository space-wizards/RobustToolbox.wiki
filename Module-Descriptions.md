* ### SS14.Shared
    * All code that is available both on server and client.
    * Mostly middle-management code. Managers, factories, events, and shared classes.

* ### SS14.Client
    * Client-specific code such as rendering, UI, input, etc.

    * #### SS14.Client.Graphics
        * Contains all of the code needed to render with SFML and CluwneLib.

* ### SS14.Server
    * Server-specific code like admin handling, player management, maps, etc.

* ### SS14.UnitTesting
    * Automated unit tests that verify whether certain sections of the code are working as intended. These are ran automatically on both Travis and AppVeyor, and if any fail your PR will light up red.
    * To run the unit tests, there's either a button somewhere in Visual Studio, or you can run `nunit-console SS14.UnitTesting/bin/Debug/UnitTesting.dll`. You can get NUnit testing from your package manager or from the [NUnit website](http://nunit.org/index.php?p=download).

    * **Note**: A lot of unit tests do not work if no GPU is accessible. For this reason, you should pass `/p:HEADLESS=1` to `msbuild` or `xbuild` to disable these tests.