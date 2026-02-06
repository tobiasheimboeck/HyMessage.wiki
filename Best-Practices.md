# Best Practices

Guidelines and recommendations for using HyMessage effectively.

## Message Formatting

### Keep Messages Readable

Avoid overusing formatting tags. Too many nested tags can make messages hard to read:

```java
// ❌ Too much formatting
HyMessages.parse("<red><bold><italic><underline>Hello!</underline></italic></bold></red>");

// ✅ Better
HyMessages.parse("<red><bold>Hello!</bold></red>");
```

### Use Consistent Color Schemes

Establish a consistent color scheme for your plugin:

```java
// Define constants for your color scheme
private static final String ERROR_COLOR = "<red>";
private static final String SUCCESS_COLOR = "<green>";
private static final String INFO_COLOR = "<gray>";
private static final String WARNING_COLOR = "<yellow>";

HyMessages.parse(ERROR_COLOR + "Error: Player not found!");
HyMessages.parse(SUCCESS_COLOR + "Success! Player joined the game.");
```

## Placeholders

### Use Descriptive Names

Use clear, descriptive placeholder names:

```java
// ✅ Good
Placeholder.of("playerName", player.getName())
Placeholder.of("itemCount", inventory.size())

// ❌ Bad
Placeholder.of("p", player.getName())
Placeholder.of("c", inventory.size())
```

### Keep Formatting in Templates

Prefer keeping formatting in the message template rather than in placeholder values:

```java
// ✅ Good
HyMessages.parse(
    "<gray>Welcome <gold><player></gold>!",
    Placeholder.of("player", player.getName())
);

// ❌ Less ideal
String formattedName = "<gold>" + player.getName() + "</gold>";
HyMessages.parse(
    "<gray>Welcome <player>!",
    Placeholder.of("player", formattedName)
);
```

## Custom Parsers

### Choose Appropriate Restrictions

Select parser restrictions based on context:

- **User Chat**: `colorsOnly()` - Prevents abuse
- **Admin Messages**: `standard()` - Full formatting
- **Console/Logs**: `simple()` - Readable without gradients

### Document Your Choices

If you use custom parsers, document why:

```java
// User chat parser - only colors allowed to prevent formatting abuse
MessageParser userChatParser = HyMessageBuilder.colorsOnly().build();
```

## Performance

### Reuse Parsers

Create parser instances once and reuse them:

```java
// ✅ Good - create once
private static final MessageParser PARSER = HyMessageBuilder.standard().build();

public void sendMessage(String text) {
    Message message = PARSER.parse(text);
    player.sendMessage(message);
}

// ❌ Bad - creates new parser every time
public void sendMessage(String text) {
    MessageParser parser = HyMessageBuilder.standard().build();
    Message message = parser.parse(text);
    player.sendMessage(message);
}
```

### Cache Parsed Messages

If you send the same message multiple times, consider caching:

```java
private final Map<String, Message> messageCache = new HashMap<>();

public Message getMessage(String template) {
    return messageCache.computeIfAbsent(template, 
        t -> HyMessages.parse(t)
    );
}
```

## Error Handling

### Handle Parsing Errors

In strict mode, parsing can throw exceptions. Handle them appropriately:

```java
try {
    Message message = parser.parse(userInput);
    player.sendMessage(message);
} catch (IllegalArgumentException e) {
    // Invalid tag in user input
    player.sendMessage(HyMessages.parse("<red>Invalid formatting!</red>"));
}
```

### Validate User Input

For user-provided messages, consider validating or sanitizing:

```java
// Strip tags from user input before parsing
String sanitized = parser.strip(userInput);
Message message = parser.parse(sanitized);
```

## Testing

### Test Different Configurations

Test your messages with different parser configurations:

```java
@Test
void testMessageWithColorsOnly() {
    MessageParser parser = HyMessageBuilder.colorsOnly().build();
    Message message = parser.parse("<red>Hello!</red>");
    assertNotNull(message);
}

@Test
void testMessageWithGradients() {
    MessageParser parser = HyMessageBuilder.standard().build();
    Message message = parser.parse("<gradient:red:blue>Hello!</gradient>");
    assertNotNull(message);
}
```

## Security

### Restrict User Input

For user-generated content, use restricted parsers:

```java
// Only allow colors for user messages
MessageParser userParser = HyMessageBuilder.colorsOnly().build();
Message userMessage = userParser.parse(userInput);
```

This prevents users from using potentially problematic tags like gradients or links.

### Sanitize External Content

When parsing content from external sources, always validate:

```java
// Strip all tags from external content
String sanitized = HyMessages.strip(externalContent);
// Then parse with your own formatting
Message message = HyMessages.parse("<gray>" + sanitized + "</gray>");
```
