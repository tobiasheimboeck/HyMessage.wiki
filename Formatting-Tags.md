# Formatting Tags

HyMessage supports a variety of formatting tags for creating rich, styled messages.

## Colors

### Named Colors

HyMessage supports 16 named colors:

```java
HyMessages.parse("<red>Red text</red>");
HyMessages.parse("<blue>Blue text</blue>");
HyMessages.parse("<green>Green text</green>");
HyMessages.parse("<yellow>Yellow text</yellow>");
```

**Available named colors**: `black`, `dark_blue`, `dark_green`, `dark_aqua`, `dark_red`, `dark_purple`, `gold`, `gray`, `dark_gray`, `blue`, `green`, `aqua`, `red`, `light_purple`, `yellow`, `white`

### Hex Colors

Use hex color codes for custom colors:

```java
HyMessages.parse("<color:#ff0000>Red text</color>");
HyMessages.parse("<c:#00ff00>Green text</c>");
HyMessages.parse("<colour:#0000ff>Blue text</colour>");
```

The `<color>` tag accepts hex colors in the format `#RRGGBB` (6 digits).

## Gradients

Create smooth color transitions with gradient tags:

```java
// Two-color gradient
HyMessages.parse("<gradient:red:blue>Gradient text</gradient>");

// Multi-color gradient
HyMessages.parse("<grnt:#ff0000:#0000ff:#00ff00>Rainbow gradient</grnt>");
```

Gradients interpolate colors character-by-character, creating a smooth transition effect.

## Decorations

Apply text decorations:

```java
HyMessages.parse("<bold>Bold text</bold>");
HyMessages.parse("<italic>Italic text</italic>");
HyMessages.parse("<underline>Underlined text</underline>");
HyMessages.parse("<monospace>Monospace text</monospace>");
```

### Short Aliases

For convenience, shorter aliases are available:

```java
HyMessages.parse("<b>Bold</b>");        // Same as <bold>
HyMessages.parse("<i>Italic</i>");     // Same as <italic>
HyMessages.parse("<u>Underline</u>");   // Same as <underline>
HyMessages.parse("<em>Emphasis</em>");  // Same as <italic>
```

## Links

Add clickable links to your messages:

```java
HyMessages.parse("<link:https://example.com>Click me!</link>");
HyMessages.parse("<url:https://example.com>Visit our website</url>");
```

When clicked, the link will open in the player's default browser.

## Reset

Reset all formatting to default:

```java
HyMessages.parse("<red>Red text <reset>Normal text</reset>");
HyMessages.parse("<r>Reset formatting</r>");
```

The `<reset>` tag closes all currently open formatting tags.

## Combining Tags

Tags can be nested and combined:

```java
HyMessages.parse("<red><bold>Red bold text</bold></red>");
HyMessages.parse("<gradient:red:blue><bold>Bold gradient</bold></gradient>");
HyMessages.parse("<link:https://example.com><blue><bold>Click me!</bold></blue></link>");
```

## Tag Syntax

All tags follow this format:

- Opening tag: `<tagname>` or `<tagname:argument>`
- Closing tag: `</tagname>`
- Self-closing: Some tags don't require closing (like `<reset>`)

Tag names are case-insensitive: `<RED>` is the same as `<red>`.
