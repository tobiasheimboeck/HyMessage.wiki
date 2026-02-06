# Custom Parsers

Create custom message parsers with the builder pattern to control which tags are allowed.

## Why Custom Parsers?

Different contexts may require different formatting capabilities:

- **User Chat**: Only allow colors to prevent abuse
- **Admin Messages**: Allow all formatting features
- **Console Output**: Simple formatting without gradients

## Builder Pattern

Use `HyMessageBuilder` to create custom parsers:

```java
import dev.spacetivity.tobi.hymessage.api.message.HyMessageBuilder;
import dev.spacetivity.tobi.hymessage.api.message.MessageParser;

MessageParser parser = HyMessageBuilder.builder()
    .enableColors(true)
    .enableGradients(false)
    .enableDecorations(true)
    .enableLinks(false)
    .strict(true)
    .build();
```

## Factory Methods

HyMessage provides convenient factory methods for common configurations:

### Standard Parser

All tags enabled (default):

```java
MessageParser parser = HyMessageBuilder.standard().build();
```

### Colors Only

Only color tags, no gradients, decorations, or links:

```java
MessageParser parser = HyMessageBuilder.colorsOnly().build();
```

### Simple Parser

Colors and decorations, but no gradients or links:

```java
MessageParser parser = HyMessageBuilder.simple().build();
```

## Configuration Options

### Enable Colors

```java
.enableColors(true)   // Allow color tags (<red>, <color:#ff0000>, etc.)
.enableColors(false)  // Disable all color tags
```

### Enable Gradients

```java
.enableGradients(true)   // Allow gradient tags (<gradient:red:blue>)
.enableGradients(false)  // Disable gradient tags
```

### Enable Decorations

```java
.enableDecorations(true)   // Allow decoration tags (<bold>, <italic>, etc.)
.enableDecorations(false)  // Disable decoration tags
```

### Enable Links

```java
.enableLinks(true)   // Allow link tags (<link:url>)
.enableLinks(false)  // Disable link tags
```

### Strict Mode

```java
.strict(true)   // Throw exception on unknown/disallowed tags
.strict(false)  // Ignore unknown/disallowed tags (default)
```

## Use Cases

### User Chat Parser

Prevent abuse by only allowing colors:

```java
MessageParser userChatParser = HyMessageBuilder.colorsOnly().build();

// Use in chat handler
String userMessage = event.getMessage();
Message formatted = userChatParser.parse(userMessage);
```

### Admin Message Parser

Allow all formatting for admin messages:

```java
MessageParser adminParser = HyMessageBuilder.standard().build();

// Use for admin notifications
Message adminMsg = adminParser.parse("<gradient:red:blue><bold>Admin Alert!</bold></gradient>");
```

### Console Output Parser

Simple formatting for console/log output:

```java
MessageParser consoleParser = HyMessageBuilder.simple().build();

// Use for console messages
Message logMsg = consoleParser.parse("<green>[INFO]</green> Server started successfully");
```

## Using Custom Parsers

### Direct Usage

```java
MessageParser customParser = HyMessageBuilder.builder()
    .enableColors(true)
    .enableGradients(false)
    .build();

Message message = customParser.parse("<red>Hello!</red>");
String plain = customParser.strip("<red>Hello!</red>");
```

### With HyMessageProvider

```java
import dev.spacetivity.tobi.hymessage.api.HyMessageProvider;

HyMessageBuilder builder = HyMessageBuilder.builder()
    .enableColors(true)
    .enableGradients(false)
    .build();

HyMessageApi api = new HyMessageApiImpl(builder);
HyMessageProvider.register(api);

// Now HyMessages.parse() uses your custom parser
Message message = HyMessages.parse("<red>Hello!</red>");
```

## Integration with HyLib

If you're using HyLib, you can configure the message parser:

```java
import dev.spacetivity.tobi.hylib.hytale.api.HytaleProvider;
import dev.spacetivity.tobi.hylib.hytale.common.HytaleApiImpl;
import dev.spacetivity.tobi.hymessage.api.message.HyMessageBuilder;

HyMessageBuilder builder = HyMessageBuilder.builder()
    .enableColors(true)
    .enableGradients(false)
    .enableDecorations(true)
    .build();

HytaleApi api = new HytaleApiImpl(classLoader, defaultLang, builder);
HytaleProvider.register(api);
```
