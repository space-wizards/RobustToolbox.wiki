First of all, the UI system is based on [Godot's](https://godot.readthedocs.io/en/3.1/tutorials/gui/index.html), however Godot's is woefully lacking in a ton of areas, and we are rapidly developing differences, so this guide is better for our purposes.

This guide should cover the basics of the UI system. You are encouraged to look at the list of existing controls and "how other things do it" after reading this.

# Meet The Control

When working with the UI system, the base thing you are working with is the `Control`. A control is any element of the GUI, for example, in the options menu:

![Options menu layout annotated with Controls in use.](https://github.com/space-wizards/asset-dump/raw/9a10b7a97ef5b4242d48c75358f99da15d3964c0/docs/ui_tutorial/options_widgets.png)

The functions of all of these should be pretty self evident:

* `SS14Window` is a window that can be moved around and such.
* `CheckBox` is a checkbox.
* `Button` is a button.

There is also one other widget in play here for layout, the `VBoxContainer`, but we'll get to that later.

`Control` is a regular C# class you can instance like any other. All the other controls like buttons are children of it.

# Parenting

Controls are arranged in a tree structure. Controls base their layout on their parent. This tree structure is also used for many other things like input, visibility, rendering, etc...

Controls also have a `Name`. This is used to distinguish them from their siblings in the same parent. Controls can be retrieved by name, although it is recommended to keep direct references around and just using those instead.

Controls deeper in the tree are drawn above thing higher up. Most complicated interfaces will have a few levels of depth in them.

To add a control as child of another, you use `AddChild`, and similar methods for removal, checking if contained (by name), etc...

```cs
var parent = new Control("parent");
var child = new Control("child");
parent.AddChild(child);

DebugTools.Assert(child.Parent == parent);
```

Now, the tree looks like this:

```
parent
└──child
```

# Basic Layout

Controls have a position and size. The position is the top left corner of the control, and is relative to the parent control. Controls "expand" down and to the right, so the bottom right corner is position + size. This makes each control a "rectangle" in which it operates. Positions are measured in "virtual" pixels.

Each control has a "minimum size". It is not possible to make the control smaller than this, period. Controls can define a minimum size with logic (for example, a button's minimum size is dependent on the font size of its text) but you can also specify a "custom" minimum size on every control that is used if it is bigger.

The UI system would be pretty awful if the position and such of controls didn't change when the parent changed, so we have two "main" ways of automatically laying out controls:

## Anchors And Margins

With anchors and margins, the size and relative position of a control is based purely on the size of the parent. The position of each side (top, left, right, bottom) of the control's rect is specified as a ratio of the parent's respective axis (anchor) and an offset (margin). For top and bottom this is the height of the parent, and analogous for horizontal.

More clearly, if we set the left anchor and margin to 0.5 and 0 respectively, the left side of the the control will be perfectly in the middle of its parent. If you change the margin to 10, it will be 10 virtual pixels to the right of said center.

Illustrated (NOT TO SCALE):

![](https://raw.githubusercontent.com/space-wizards/asset-dump/e56c04338b7984ac17d7f93ceb9643c8e785bb70/docs/ui_tutorial/anchor_layout.png)

Now, this is perfect for aligning things in say the main HUD, but for regular windows most things are laid out sequentially in some form of another. While you could do this by just positioning each manually with anchors, this is very tedious and error prone, which brings us to...

## Containers

To put it simply, a `Container` is a control that just lays out its children automatically with some special logic. The most simple of these is the `BoxContainer`, and its implementations `VBoxContainer` and `HBoxContainer`, which lay out things sequantially. These are some incredibly common controls.

`BoxContainer` lay out their children one by one, side by side. `HBoxContainer` works left to right, `VBoxContainer` top to bottom.
This is used in the above options menu to lay out all the controls one by one automatically. Box containers also make every element have their minimum size, except ones set to expand (see "Size Flags" below)

These containers will also make their own minimum size fit the sum of their children. A `VBoxContainer` with no separation and 3 elements with a minimum height of 10 each will have a total minimum height of 30 (3*10)

### Size Flags

*Size Flags* are flags that control how a container should lay out a control. Size flags are separate for horizontal and vertical. As the name implies, they can be mixed and matched (toa degree).

There are 5 "useful" size flags:

* `None`: Essentially a "shrink begin". The control shrinks to its minimum size when laid out, aligned to the begin of the area the container gives it.
* `Fill` (default for most): The control takes up all the space given to it by the control, but the control should not push others to give it this.
* `Expand`: Tells the container to make this control as big as possible, including by pushing away other controls.
* `ShrinkCenter`: Like `None`, but aligns the control to the center on the relevant axis.
* `ShrinkEnd`: Like `None`, but aligns the control to the end on the relevant axis.

As you may be able to guess, `Fill`, `ShrinkCenter`, `ShrinkEnd` and `None` are mutually exclusive behavior wise. Don't mix them. 

It should be noted that behavior of these can be quite unexpected in a lot of controls. For example, if a `VBoxContainer` has a single child set to `Fill`, that child will not be the full size of the `VBoxContainer`. In this case you want to mark the control as `FillExpand`. As such, `Fill` and the shrink parameters all behave the same on a box container too. They behave differently when combined with `Expand` however. To align a control to the end of a box container, you can you `ShrinkEnd` and `Expand` together, for example.

If two siblings have `Expand`, their area will be shared in accordance to their `SizeFlagsStretchRatio`. If they both have it at 1, they will each get the same area. If A has it at 3 and B at 1, A will get 3/4th of the area, and B 1/4th.