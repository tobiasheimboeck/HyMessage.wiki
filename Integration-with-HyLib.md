# Integration with HyLib

HyMessage is used by [HyLib](https://github.com/tobiasheimboeck/HyLib) for its localization system.

## Default Integration

When using HyLib, HyMessage is automatically integrated. HyLib uses HyMessage's `MessageParser` to format translated messages.

```java
import dev.spacetivity.tobi.hylib.hytale.api.HyMessages;
import dev.spacetivity.tobi.hylib.hytale.api.localization.LangKey;

// HyLib automatically uses HyMessage for formatting
Message message = HyMessages.translate(LangKey.of("welcome.message"), lang);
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

## Use Cases

### User-Facing Messages

For messages shown to players, you might want to restrict formatting:

```java
HyMessageBuilder userMessages = HyMessageBuilder.colorsOnly().build();
HytaleApi api = new HytaleApiImpl(classLoader, defaultLang, userMessages);
```

### Admin Messages

For admin notifications, allow all formatting:

```java
HyMessageBuilder adminMessages = HyMessageBuilder.standard().build();
HytaleApi api = new HytaleApiImpl(classLoader, defaultLang, adminMessages);
```

## Accessing HyMessage Directly

You can also access HyMessage directly from HyLib:

```java
import dev.spacetivity.tobi.hylib.hytale.api.HytaleProvider;
import dev.spacetivity.tobi.hymessage.api.message.MessageParser;

MessageParser parser = HytaleProvider.getApi().getMessageParser();
Message message = parser.parse("<red>Hello!</red>");
```

This uses the same parser instance configured for HyLib.
