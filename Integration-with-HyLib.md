# Integration with HyLib

HyMessage is used by [HyLib](https://github.com/tobiasheimboeck/HyLib) for its localization system.

## Architecture

HyLib includes `hymessage-common` in its plugin JAR, which means:

- **You don't need to install `hymessage-plugin` separately** when using HyLib
- HyLib automatically initializes HyMessage during its own initialization
- Both libraries work together seamlessly

### How It Works

1. HyLib includes `hymessage-api` and `hymessage-common` as dependencies
2. `hymessage-common` is bundled into the `hylib-plugin` JAR
3. When HyLib initializes, it registers `HyMessageApiImpl` with `HyMessageProvider`
4. You can use HyMessage's API directly without any additional setup

## Using HyMessage with HyLib

### Automatic Initialization

When you initialize HyLib, HyMessage is automatically initialized:

```java
import dev.spacetivity.tobi.hylib.hytale.api.HytaleProvider;
import dev.spacetivity.tobi.hylib.hytale.common.HytaleApiImpl;

// Initialize HyLib (this also initializes HyMessage)
HytaleApi api = new HytaleApiImpl(classLoader, defaultLang);
HytaleProvider.register(api);

// HyMessage is now ready to use!
import dev.spacetivity.tobi.hymessage.api.HyMessages;
Message message = HyMessages.parse("<red>Hello!</red>");
```

### Direct API Access

You can use HyMessage's API directly:

```java
import dev.spacetivity.tobi.hymessage.api.HyMessages;
import dev.spacetivity.tobi.hymessage.api.placeholder.Placeholder;

// Parse messages
Message message = HyMessages.parse("<red>Hello <bold>world</bold>!");

// With placeholders
Message message = HyMessages.parse(
    "<gray>Hello <name>!",
    Placeholder.of("name", "Player")
);

// Strip tags
String plain = HyMessages.strip("<red>Hello!</red>");
```

### Using HyLib's Localization

HyLib's localization system uses HyMessage internally for parsing formatted messages:

```java
import dev.spacetivity.tobi.hylib.hytale.api.HytaleProvider;
import dev.spacetivity.tobi.hylib.hytale.api.localization.LocalizationService;
import dev.spacetivity.tobi.hylib.hytale.api.localization.LangKey;
import dev.spacetivity.tobi.hylib.hytale.api.localization.Lang;

// Get LocalizationService from HyLib
LocalizationService localizationService = HytaleProvider.getApi().getLocalizationService();

// Translate messages (HyMessage is used internally for parsing)
Message message = localizationService.translate(
    LangKey.of("welcome.message"),
    Lang.of("en")
);
```

## Custom Parser Configuration

You can configure the message parser used by HyLib:

```java
import dev.spacetivity.tobi.hylib.hytale.api.HytaleProvider;
import dev.spacetivity.tobi.hylib.hytale.common.HytaleApiImpl;
import dev.spacetivity.tobi.hymessage.api.message.HyMessageBuilder;

// Create custom parser configuration
HyMessageBuilder builder = HyMessageBuilder.builder()
    .enableColors(true)
    .enableGradients(false)      // Disable gradients for user-facing messages
    .enableDecorations(true)
    .enableLinks(false)
    .build();

// Initialize HytaleApi with custom parser
HytaleApi api = new HytaleApiImpl(classLoader, defaultLang, builder);
HytaleProvider.register(api);
```

This custom parser will be used by both:
- HyLib's localization system
- Direct HyMessage API calls

## Use Cases

### User-Facing Messages

For messages shown to players, you might want to restrict formatting:

```java
HyMessageBuilder userMessages = HyMessageBuilder.colorsOnly().build();
HytaleApi api = new HytaleApiImpl(classLoader, defaultLang, userMessages);
HytaleProvider.register(api);
```

### Admin Messages

For admin notifications, allow all formatting:

```java
HyMessageBuilder adminMessages = HyMessageBuilder.standard().build();
HytaleApi api = new HytaleApiImpl(classLoader, defaultLang, adminMessages);
HytaleProvider.register(api);
```

## Accessing HyMessage Directly

You can also access HyMessage's parser directly from HyLib:

```java
import dev.spacetivity.tobi.hylib.hytale.api.HytaleProvider;
import dev.spacetivity.tobi.hymessage.api.message.MessageParser;

MessageParser parser = HytaleProvider.getApi().getMessageParser();
Message message = parser.parse("<red>Hello!</red>");
String plain = parser.strip("<red>Hello!</red>");
```

This uses the same parser instance configured for HyLib.

## Benefits of Integration

- **No separate plugin needed**: HyLib includes `hymessage-common`, so you don't need `hymessage-plugin`
- **Automatic initialization**: HyMessage is initialized when HyLib starts
- **Shared configuration**: Both libraries use the same parser configuration
- **Seamless integration**: HyLib's localization uses HyMessage internally

## Standalone Usage

If you want to use HyMessage **without** HyLib, you need to:

1. Add `hymessage-api` and `hymessage-common` as dependencies
2. Install the `hymessage-plugin` mod separately
3. Initialize HyMessage in your plugin

See [Installation](Installation) for details on standalone usage.
