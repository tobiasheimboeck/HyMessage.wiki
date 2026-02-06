# API Reference

Complete reference for the HyMessage API.

## Static Facade: HyMessages

The `HyMessages` class provides convenient static methods for parsing messages.

### Methods

#### `parse(String text)`

Parses a formatted string into a Hytale Message.

```java
Message message = HyMessages.parse("<red>Hello!</red>");
```

**Parameters:**
- `text` - String with formatting tags

**Returns:** Parsed `Message` object

**Throws:** `NullPointerException` if text is null

#### `parse(String text, Placeholder... placeholders)`

Parses a formatted string with placeholders into a Hytale Message.

```java
Message message = HyMessages.parse(
    "<gray>Hello <name>!",
    Placeholder.of("name", "Player")
);
```

**Parameters:**
- `text` - String with formatting tags and placeholders
- `placeholders` - Named placeholders to replace

**Returns:** Parsed `Message` object with placeholders replaced

**Throws:** `NullPointerException` if text is null

#### `strip(String text, Placeholder... placeholders)`

Removes all formatting tags from a string, returning only plain text.

```java
String plain = HyMessages.strip("<red>Hello <bold>world</bold>!");
// Returns: "Hello world!"
```

**Parameters:**
- `text` - String with formatting tags
- `placeholders` - Optional named placeholders to replace before stripping

**Returns:** Plain text with all tags removed

**Throws:** `NullPointerException` if text is null

#### `builder()`

Returns a new `HyMessageBuilder` instance.

```java
HyMessageBuilder builder = HyMessages.builder();
```

**Returns:** New builder instance

## MessageParser Interface

For more control, use the `MessageParser` interface directly.

### Obtaining a Parser

```java
import dev.spacetivity.tobi.hymessage.api.HyMessageProvider;
import dev.spacetivity.tobi.hymessage.api.message.MessageParser;

MessageParser parser = HyMessageProvider.getApi().getMessageParser();
```

### Methods

All methods from `HyMessages` are also available on `MessageParser`:

- `Message parse(String text)`
- `Message parse(String text, Placeholder... placeholders)`
- `String strip(String text, Placeholder... placeholders)`

## HyMessageBuilder Interface

Builder for creating custom message parsers.

### Factory Methods

#### `builder()`

Creates a new builder instance.

```java
HyMessageBuilder builder = HyMessageBuilder.builder();
```

#### `standard()`

Creates a builder with standard configuration (all tags enabled).

```java
HyMessageBuilder builder = HyMessageBuilder.standard();
```

#### `colorsOnly()`

Creates a builder with colors-only configuration.

```java
HyMessageBuilder builder = HyMessageBuilder.colorsOnly();
```

#### `simple()`

Creates a builder with simple configuration (colors and decorations).

```java
HyMessageBuilder builder = HyMessageBuilder.simple();
```

### Configuration Methods

All methods return `this` for method chaining.

#### `enableColors(boolean enabled)`

Enables or disables color tags.

#### `enableGradients(boolean enabled)`

Enables or disables gradient tags.

#### `enableDecorations(boolean enabled)`

Enables or disables decoration tags.

#### `enableLinks(boolean enabled)`

Enables or disables link tags.

#### `strict(boolean strict)`

Enables or disables strict mode.

### Building

#### `build()`

Builds a `MessageParser` instance with the configured settings.

```java
MessageParser parser = builder.build();
```

**Returns:** Configured `MessageParser` instance

**Throws:** `IllegalStateException` if HyMessageApi is not registered

## Placeholder

Named placeholder for message strings.

### Factory Method

#### `of(String name, Object value)`

Creates a named placeholder.

```java
Placeholder placeholder = Placeholder.of("name", "Value");
```

**Parameters:**
- `name` - Placeholder name (used as `{name}` in message)
- `value` - Value to replace (converted via `String.valueOf()`)

**Returns:** New `Placeholder` instance

**Throws:** `NullPointerException` if name is null

## HyMessageProvider

Global access to `HyMessageApi`.

### Methods

#### `getApi()`

Returns the registered `HyMessageApi` instance.

```java
HyMessageApi api = HyMessageProvider.getApi();
```

**Returns:** Registered API instance

**Throws:** `IllegalStateException` if no API has been registered

#### `register(HyMessageApi api)`

Registers the `HyMessageApi` for global access.

```java
HyMessageProvider.register(new HyMessageApiImpl());
```

**Parameters:**
- `api` - API instance to register

**Throws:** `NullPointerException` if api is null

## HyMessageApi Interface

Main API for HyMessage functionality.

### Methods

#### `getMessageParser()`

Returns the default message parser.

```java
MessageParser parser = api.getMessageParser();
```

**Returns:** Message parser instance

#### `createMessageParser(HyMessageBuilder builder)`

Creates a new message parser with the configuration from the builder.

```java
MessageParser parser = api.createMessageParser(builder);
```

**Parameters:**
- `builder` - Builder with desired configuration

**Returns:** New message parser instance

**Throws:** `NullPointerException` if builder is null

#### `createBuilder()`

Creates a new `HyMessageBuilder` instance.

```java
HyMessageBuilder builder = api.createBuilder();
```

**Returns:** New builder instance
