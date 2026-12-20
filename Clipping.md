# Clipping

## Quick start

Clipping is expressed with `UIClipItem`, a layout pipeline item that writes a clip
rectangle onto the child views.

```csharp
new UIClipItem(container)
{
    Position = new DynamicValue<Coord2>(new Coord2(new Vector2(20, 20), Vector2.Zero)),
    Size = new DynamicValue<Coord2>(new Coord2(new Vector2(300, 200), Vector2.Zero)),
};
```

- `Position` / `Size` are relative to the **container that owns the clip item**.
- The clip rect is stored in that container's local display space.
- Multiple clip items on one container are intersected at write time.

## Multi-level clipping

When a container composes a child view it computes:

```
child clip = inherited clip (screen space) ∩ local clip (this container)
```

The result is a convex polygon (`UIClipRegion`), not necessarily a rectangle —
rotating a rectangle produces a quad. Clips are then intersected in screen space.

Consumers:

- **Leaves** — `UIView.WriteVertices` clips triangles against the polygon.
- **Container self content** — the container's own background is clipped too.
- **Child containers** — the region is passed further down.
- **ShaderContainer** — material pass uses the container's *own* clip only;
  ancestor clipping happens on the composited quad.

## Own clip vs ancestor clip

- A container's own clip lives in its local space and rotates with it.
- An ancestor clip is fixed relative to that ancestor. In a rotating descendant's
  local space it counter-rotates, so it is applied in screen space at composition.

This is why the `ShaderContainer` material is clipped by its own clip, while
ancestor clipping is left to the final quad: re-clipping the material every frame
for a rotating container would not make the result more correct.

## Cost

The abstraction layer has no scissor or stencil, so clipping is CPU vertex
clipping (Sutherland–Hodgman). It only runs when a clip is active.
