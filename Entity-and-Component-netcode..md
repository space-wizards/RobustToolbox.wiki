# Entity netcode: what is it

The entity netcode is the system that synchronizes the client and server. If you move around everybody has to obviously see it.
When talking about entity netcode, there are two important parts to the front-facing API: replication, and messaging.
**Replication** is primarily sending variables and the alike from the server to clients. This only happens in one direction, it's always server to client, and all clients receive them. This is stuff like icon changes, movement, etc...
**Messaging** is sending *events*. Where replication is for variables, events are effectively for method calls across the network. These can go in both directions, and if going from client to server, it can both be to *all* clients or specific ones.

# Preparations

First of all, for an entity (and its components) to be replicated, it has to be spawned on the server. Entities *can* be spawned independently client side, but these will be local to that client. If an entity is spawned server side it is always automatically replicated.

For a component to be replicated, it has to first of all have an owning entity, second of all have a *`NetID`*. Because component implementations aren't shared, these IDs are used so that the client and server know which component the other is talking about. These IDs are `uint`s and should never be changed, so you're best off defining them with an arrow:

```cs
public class DooHickyComponent : IComponent
{
    public override string Name => "DooHicky";
    public override uint NetID => NetIDs.DOO_HICKY;

    // ...
}
```

Net IDs are defined by constants in `SS14.Shared/GameObjects/Component/NetIDs.cs`. **Always use these.**

# Replication

## Entities

It is currently not possible to replicate entity data.

## Components

Component replication uses *component states*. These states are made by the server, sent to the client, and read by the client side component so it can update.

To do this you're need to define a subtype of `SS14.Shared.GameObjects.ComponentState`. These classes are put in `Shared`, under `SS14.Shared/GameObjects/Component`.

First let's take that doo hicky from above, add some stuff and use it as example, however:

```cs
// NOTE: This specific snippet is server-side code. For this tutorial we'll assume the components are basically copies of each other.
// Though when client or server-specific code is used it is marked.
using SS14.Shared.GameObjects;
using SS14.Shared.GameObjects.Components;

namespace SS14.Server.GameObjects
{
    public class DooHickyComponent : Component
    {
        // Name, needed by all components.
        public override string Name => "DooHicky";
        // Net ID, required to sync across the network.
        // IMPORTANT: the type is uint?, NOT uint. The question mark means it's nullable.
        public override uint? NetID => NetIDs.DOO_HICKY;

        // The variable that we will be replicating.
        public bool DoTheStuff { get; set; }
    }
}
```

Let's add the Net ID to the end of `SS14.Shared/GameObjects/Components/NetIDs.cs`:

```cs
        // ...
        public const uint WEARABLE_ANIMATED_SPRITE = 19;
        public const uint TRIGGERABLE = 20;
        // Our guy
        public const uint DOO_HICKY = 21;
    }
}
```

So we're gonna want a state for the component first of all, let's declare it and put it in `Shared`:

```cs
[Serializable]
public class DooHickyComponentState : ComponentState
{
    public bool DoTheStuff { get; set; }

    public DooHickyComponentState(bool doTheStuff)
        : base(NetIDs.DOO_HICKY)
    {
        DoTheStuff = doTheStuff;
    }
}
```

Important to note is that the state should always call the parent constructor with the Net ID. Also everything has to be serializable.

Armed with this powerful new state, we will first write the **server-side code**. This is responsible for creating it and providing it with the data it needs. Only one thing needs to be done, and that's overriding `GetComponentState()` to return the state:

```cs
// SERVER SIDE CODE.
public override ComponentState GetComponentState()
{
    return new DooHickyComponentState(DoTheStuff);
}
```

Server side should be done now. There's still a bit of client work to be done, however. We need to tell the client what type of component state to expect and to write the code to update the data according to the state:

```cs
// CLIENT SIDE CODE.
public override Type StateType => typeof(DooHickyComponentState);

public override void HandleComponentState(dynamic state)
{
    // NOTE: the state is passed in as dynamic.
    // The type is guaranteed to be correct as long as StateType is correct,
    // But DO NOT use the weakly typed features of dynamic.
    // ALWAYS cast immediately in some way or another.
    DooHickyComponentState dooHickyState = state;
    DoTheStuff = dooHickyState.DoTheStuff;
}
```

... And you're done!

PS: by default, components only replicate if there is an equivalent component on the other side already (spawned from the prototype for example). If you add a component to an entity server side, this component will not automatically be added client side *unless* you override the `NetworkSynchronizeExistence` boolean on the component to `true`.

# Messaging

## Entities

Entity messaging is an unknown wild wasteland right now. Can't answer yet.

## Components

Unlike the giant read that was the replication section, this bit is actually quite straightforward!

To send a message to the other side of the network, there's two methods on `IEntity` to handle this for you:
* `SendComponentNetworkMessage(IComponent component, NetDeliveryMethod method, params object[] messageParams)`
* `SendDirectedComponentNetworkMessage(IComponent component, NetDeliveryMethod method, NetConnection recipient, params object[] messageParams)`

They're mostly identical except for one difference, the latter only sends to one client (the `recipient` parameter), the former to all clients. We'll focus on the former because it's simpler.

How do you use it? Simple. You call it, give it the component, reliability (I recommend `NetDeliveryMethod.ReliableUnordered` unless you want to have your messages go missing at random) and a list of arguments.
The virtual method `HandleNetworkMessage(IncomingEntityComponentMessage message, NetConnection client)` will then be called on the receiving end, with `message.MessageParameters` being an `object[]` made out of the `params object[] messageParams`.
**