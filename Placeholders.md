# Placeholders

Placeholders allow you to dynamically replace content in your messages.

## Basic Usage

Use placeholders to insert dynamic values:

```java
import dev.spacetivity.tobi.hymessage.api.HyMessages;
import dev.spacetivity.tobi.hymessage.api.placeholder.Placeholder;

HyMessages.parse(
    "<green>Welcome <player>! You have <count> items.",
    Placeholder.of("player", "Steve"),
    Placeholder.of("count", 42)
);
```

Placeholders use the format `{name}` in your message string and are replaced before parsing.

## Creating Placeholders

Use `Placeholder.of()` to create placeholders:

```java
Placeholder.of("name", "Value")
Placeholder.of("count", 42)
Placeholder.of("percentage", 95.5)
```

The value is automatically converted to a string using `String.valueOf()`.

## Multiple Placeholders

You can use multiple placeholders in a single message:

```java
HyMessages.parse(
    "<gray>Player <player> joined the game. Total players: <total>",
    Placeholder.of("player", playerName),
    Placeholder.of("total", playerCount)
);
```

## Placeholder Order

Placeholders are replaced in the order they appear in the message, not the order they're provided:

```java
// Both of these work the same way:
HyMessages.parse("{first} {second}", 
    Placeholder.of("first", "Hello"),
    Placeholder.of("second", "World")
);

HyMessages.parse("{first} {second}", 
    Placeholder.of("second", "World"),
    Placeholder.of("first", "Hello")
);
```

## Common Use Cases

### Player Names

```java
HyMessages.parse(
    "<green>Welcome <player>!",
    Placeholder.of("player", player.getName())
);
```

### Numbers and Counts

```java
HyMessages.parse(
    "<yellow>You have <count> items in your inventory.",
    Placeholder.of("count", inventory.size())
);
```

### Status Messages

```java
HyMessages.parse(
    "<green>Server Status: <status>",
    Placeholder.of("status", isOnline ? "Online" : "Offline")
);
```

## Placeholders with Formatting

Placeholders are replaced before parsing, so you can include formatting tags in placeholder values:

```java
String playerName = "<gold>" + player.getName() + "</gold>";
HyMessages.parse(
    "Welcome <player>!",
    Placeholder.of("player", playerName)
);
```

However, it's generally better to keep formatting in the message template:

```java
// Better approach
HyMessages.parse(
    "<gray>Welcome <gold><player></gold>!",
    Placeholder.of("player", player.getName())
);
```
