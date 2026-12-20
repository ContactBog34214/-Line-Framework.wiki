# -Line-Framework Wiki

A C# game / interactive application framework built on .NET, with a focus on rhythm games
and a custom container-based UI.

The wiki is organised from the outside in:

1. **Getting started** — create a project, set up logging, mount application modules.
2. **UI** — `UIContainer`, clipping, `ShaderContainer`, nested `UIWindow`s,
   `UIRootContainer` / rendering, text.
3. **Input and audio** — modular input handlers and the `IAudioSystem` node tree
   (miniaudio backend, plugins, input capture, recording).
4. **Framework internals** — what `Default.App` provides, then the abstraction layer underneath.

## Start here

- [Your First Project](Your-First-Project)
- [Logging](Logging)
- [Application Modules](Application-Modules)

## Repository layout

```
Line.Framework          Core: UI abstractions, layout, clipping, input events, graphics interfaces
Line.Framework.Default  Implementations: SDL3 / Veldrid backends, UI widgets, App modules
SimpleGame              Sample application
```

## Status

- Window system, graphics abstraction, UIContainer UI system: done
- Input system (modular handlers + UI input tree): done
- Text system (HarfBuzz shaping + Skia colour glyphs): done
- Audio system (`IAudioSystem` node tree + miniaudio backend): done
- UI rendering (`UIRootContainer`, arbitrary root/target rendering, offscreen
  triple-buffer presentation): done
