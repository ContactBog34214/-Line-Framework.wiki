# Text

Text layout is split the same way as the rest of the framework: the core defines
contracts and the layout algorithm, `Default` provides the font backend
(HarfBuzz + Skia).

## Quick start

```csharp
var title = new UIText(res)          // needs a ResourceManager (fonts are "Font" resources)
{
    FontId = ["Noto Sans SC", "Gen Jyuu Gothic"],   // list = fallback order
    FontSize = 48,
    color = new RgbaFloat(1f, 1f, 1f, 1f),
    Text = "Hello 世界 😀",
    Position = new Coord2(new Vector2(40, 40), Vector2.Zero),
    Size = new Coord2(new Vector2(600, 80), Vector2.Zero),
};
root.AddChild(title);
```

- `FontId` is a list of font resource ids (or family-name aliases registered via
  `ResourceManager.AddAlias`); the first font containing the glyph wins.
- `UIText` wraps and lays out text automatically; `Text` is a `DynamicValue<string>`.
- `UIInput` uses the same font provider (and uses `FontId` the same way).

## Core (`Line.Framework/UI/Text`)

- `ITextLayout` / `DefaultTextLayout`: shaping-aware layout result
  (`TextLayoutResult`: wrapped text, lines, size).
- `TextGrapheme`: grapheme-cluster segmentation used for cursor movement,
  selection and wrapping (emoji and combining marks stay together).
- `ITextFont` / `ITextFontProvider`: font abstraction the layout asks for glyphs,
  advances and kerning.
- `FontTexture`: cached glyph bitmap for a glyph/size pair.

## Default font backend (`Line.Framework.Default/ResourceManager/Font.cs`)

- HarfBuzzSharp does shaping (script, direction, kerning); SkiaSharp rasterises
  glyphs, including **colour glyphs** (COLR/CPAL, CBDT/sbix, SVG tables).
- Font resources are loaded in `Default` (`RFont : IResource`, `TFont : ResourceType`);
  `ResourceManager.GetResource<Font>(id)` returns a `Font` handle.
- `UIText.FontId` accepts a list of font ids: the first font that has the glyph
  is used, others act as fallback. `AutoLoadAssets` in `SimpleGame` registers
  each font's family name as a resource alias (`"Noto Sans SC"` etc.).
- Font resources are never auto-released (`CanBeFree = false`); releasing would
  require re-parsing the TTF and rebuilding glyph textures.

## Assets

- Supported extensions in `SimpleGame.AutoLoadAssets`: `.ttf` / `.otf` (fonts),
  `.png` (images), `.mp3` / `.wav` / `.ogg` / `.flac` (audio).
- Emoji fonts (Noto Colour Emoji / COLRv1) ship with `SimpleGame/assets`; the
  loader skips duplicate families.
