# Basic Usage

Learn the basics of using HyMessage in your Hytale plugin.

## Initialization

Initialize HyMessage in your plugin's `setup()` method:

```java
import dev.spacetivity.tobi.hymessage.api.HyMessageProvider;
import dev.spacetivity.tobi.hymessage.common.HyMessageApiImpl;

public class MyPlugin extends JavaPlugin {
    
    @Override
    protected void setup() {
        super.setup();
        
        // Initialize HyMessage
        HyMessageProvider.register(new HyMessageApiImpl());
    }
}
```

## Parsing Messages

### Simple Messages

Parse a formatted string into a Hytale Message:

```java
import dev.spacetivity.tobi.hymessage.api.HyMessages;
import com.hypixel.hytale.server.core.Message;

Message message = HyMessages.parse("<red>Hello <bold>world</bold>!");
player.sendMessage(message);
```

### With Placeholders

Use placeholders for dynamic content:

```java
import dev.spacetivity.tobi.hymessage.api.placeholder.Placeholder;

Message message = HyMessages.parse(
    "<gray>Hello <name>!",
    Placeholder.of("name", "Player")
);
player.sendMessage(message);
```

### Multiple Placeholders

You can use multiple placeholders:

```java
Message message = HyMessages.parse(
    "<green>Welcome <player>! You have <count> items.",
    Placeholder.of("player", player.getName()),
    Placeholder.of("count", inventory.size())
);
player.sendMessage(message);
```

## Stripping Tags

Remove all formatting tags to get plain text:

```java
String plain = HyMessages.strip("<red>Hello <bold>world</bold>!");
// Returns: "Hello world!"
```

This is useful for logging or displaying messages without formatting.

## Common Patterns

### Error Messages

```java
Message error = HyMessages.parse("<red>Error: <message>", 
    Placeholder.of("message", errorMessage)
);
player.sendMessage(error);
```

### Success Messages

```java
Message success = HyMessages.parse("<green>Success! <action>", 
    Placeholder.of("action", "Player joined the game")
);
player.sendMessage(success);
```

### Info Messages

```java
Message info = HyMessages.parse("<gray>[Info] <message>", 
    Placeholder.of("message", infoText)
);
player.sendMessage(info);
```

### Status Messages

```java
Message status = HyMessages.parse(
    "<green>Server Status: <status>",
    Placeholder.of("status", isOnline ? "Online" : "Offline")
);
player.sendMessage(status);
```

## Using the Parser Directly

For more control, use the `MessageParser` interface directly:

```java
import dev.spacetivity.tobi.hymessage.api.HyMessageProvider;
import dev.spacetivity.tobi.hymessage.api.message.MessageParser;

MessageParser parser = HyMessageProvider.getApi().getMessageParser();
Message message = parser.parse("<red>Hello!</red>");
String plain = parser.strip("<red>Hello!</red>");
```

## Next Steps

- [Formatting Tags](Formatting-Tags) - Learn about all available tags
- [Placeholders](Placeholders) - Advanced placeholder usage
- [Custom Parsers](Custom-Parsers) - Configure parser behavior
