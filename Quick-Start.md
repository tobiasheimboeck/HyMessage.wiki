# Quick Start Guide

Get started with HyMessage in minutes!

## Before You Start

**Important:** If you're using [HyLib](https://github.com/tobiasheimboeck/HyLib), HyMessage is already included. You don't need to install anything - just use the API directly. See [Integration with HyLib](Integration-with-HyLib) for details.

If you want to use HyMessage **standalone** (without HyLib), follow the installation steps below.

## Installation

### Gradle (Kotlin DSL)

```kotlin
repositories {
    maven {
        name = "GitHubPackages"
        url = uri("https://maven.pkg.github.com/tobiasheimboeck/HyMessage")
        credentials {
            username = project.findProperty("github.username") as String? ?: System.getenv("GITHUB_ACTOR")
            password = project.findProperty("github.token") as String? ?: System.getenv("GITHUB_TOKEN")
        }
    }
}

dependencies {
    implementation("dev.spacetivity.tobi.hymessage:hymessage-api:1.0-SNAPSHOT")
    implementation("dev.spacetivity.tobi.hymessage:hymessage-common:1.0-SNAPSHOT")
}
```

### Gradle (Groovy)

```groovy
repositories {
    maven {
        name = "GitHubPackages"
        url = uri("https://maven.pkg.github.com/tobiasheimboeck/HyMessage")
        credentials {
            username = project.findProperty("github.username") ?: System.getenv("GITHUB_ACTOR")
            password = project.findProperty("github.token") ?: System.getenv("GITHUB_TOKEN")
        }
    }
}

dependencies {
    implementation("dev.spacetivity.tobi.hymessage:hymessage-api:1.0-SNAPSHOT")
    implementation("dev.spacetivity.tobi.hymessage:hymessage-common:1.0-SNAPSHOT")
}
```

### Maven

```xml
<repositories>
    <repository>
        <id>GitHubPackages</id>
        <url>https://maven.pkg.github.com/tobiasheimboeck/HyMessage</url>
        <credentials>
            <username>${env.GITHUB_ACTOR}</username>
            <password>${env.GITHUB_TOKEN}</password>
        </credentials>
    </repository>
</repositories>

<dependencies>
    <dependency>
        <groupId>dev.spacetivity.tobi.hymessage</groupId>
        <artifactId>hymessage-api</artifactId>
        <version>1.0-SNAPSHOT</version>
    </dependency>
    <dependency>
        <groupId>dev.spacetivity.tobi.hymessage</groupId>
        <artifactId>hymessage-common</artifactId>
        <version>1.0-SNAPSHOT</version>
    </dependency>
</dependencies>
```

## Basic Usage

### Initialize HyMessage (Standalone)

If you're using HyMessage standalone (without HyLib), you need to initialize it in your plugin's `setup()` method:

```java
import dev.spacetivity.tobi.hymessage.api.HyMessageProvider;
import dev.spacetivity.tobi.hymessage.common.HyMessageApiImpl;

@Override
protected void setup() {
    super.setup();
    
    // Initialize HyMessage
    HyMessageProvider.register(new HyMessageApiImpl());
}
```

**Note:** You also need to install the `hymessage-plugin` mod in your Hytale server's mods directory. The plugin handles initialization automatically.

### Using with HyLib

If you're using HyLib, HyMessage is already initialized. Just use the API:

```java
import dev.spacetivity.tobi.hymessage.api.HyMessages;

// HyMessage is already initialized by HyLib
Message message = HyMessages.parse("<red>Hello!</red>");
```

### Parse Messages

```java
import dev.spacetivity.tobi.hymessage.api.HyMessages;
import com.hypixel.hytale.server.core.Message;

// Simple message
Message message = HyMessages.parse("<red>Hello <bold>world</bold>!");
player.sendMessage(message);

// With placeholders
Message message = HyMessages.parse(
    "<gray>Hello <name>!",
    Placeholder.of("name", "Player")
);
player.sendMessage(message);
```

## Next Steps

- Learn about [Formatting Tags](Formatting-Tags)
- Explore [Placeholders](Placeholders)
- Check out [Custom Parsers](Custom-Parsers)
