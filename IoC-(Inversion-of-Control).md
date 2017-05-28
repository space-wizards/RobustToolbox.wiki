You may have seen this thing called `IoC`. What is this mysterious and hard to type acronym? You've come to the right place.

# What is IoC?
IoC stands for *Inversion of Control*. What our `IoCManager` does is more specifically *Dependency Injection* (but at the time of writing really god damn poorly)

At it's core, Dependency Injection means that instead of saying "I want this specific log manager", you just say "I want a thing that can log messages for me".

How does this work? C# interfaces! In the above example, you wouldn't refer to a static `LogManager`, instead you would tell IoC to fetch *anything* that implements `ILogManager` for you to use.

This creates cleaner, easier to test and more maintainable code.

In theory, the actual implementation we currently have is pretty terrible and it's due for a rewrite.

# How do I use it?
Quite simple. You need two things, an interface, and something implementing that interface.

The interface needs to inherit the `IIoCInterface` to make IoC be able to discover it.
The implementation needs to have the `IoCTargetAttribute`. If it doesn't it won't be detected.

```cs
using SS14.Shared.IoC;

public interface IFoo : IIoCInterface
{
    void Bar();
}

[IoCTarget]
public class Foo : IFoo
{
    public void Bar() => Console.WriteLine("Baz!");
}
```

And then to use this, you simply do...
```cs
IoCManager.Resolve<IFoo>().Bar();
```

The `IoCManager` has some other methods too, check their definition in [`SS14.Shared/IoC/IoCManager.cs`](https://github.com/space-wizards/space-station-14/blob/master/SS14.Shared/IoC/IoCManager.cs) for details.