# Installation

Install HyMessage in your Hytale plugin project.

## Architecture Overview

HyMessage is designed as a **standalone Hytale mod** that can be used independently or as a dependency for other plugins like HyLib.

### Project Structure

HyMessage follows a modular structure:

```
HyMessage/
├── hymessage-api/          # Interfaces and Provider (API layer)
│   ├── HyMessageApi        # Main API interface
│   ├── HyMessageProvider   # Global access provider
│   ├── HyMessages          # Static facade
│   ├── MessageParser       # Parser interface
│   └── HyMessageBuilder    # Builder interface
│
├── hymessage-common/       # Implementation (common layer)
│   ├── HyMessageApiImpl    # API implementation
│   ├── MessageParserImpl   # Parser implementation
│   └── HyMessageBuilderImpl # Builder implementation
│
└── hymessage-plugin/       # Hytale plugin (runtime)
    └── HyMessagePlugin     # Plugin initialization
```

### Deployment Model

HyMessage is deployed as **Maven packages** (`hymessage-api` and `hymessage-common`), allowing other plugins to use it as a dependency without requiring the `hymessage-plugin` to be installed separately.

**Key Points:**
- `hymessage-common` contains the implementation and can be bundled with either:
  - `hymessage-plugin` (standalone usage)
  - `hylib-plugin` (when using HyLib)
- If you use **HyLib**, you don't need to install the `hymessage-plugin` separately - HyLib includes `hymessage-common` and handles initialization
- If you use **HyMessage standalone**, you need to install the `hymessage-plugin` mod

## Installation Options

### Option 1: Using HyMessage Standalone

If you want to use HyMessage independently (without HyLib):

#### Step 1: Add Dependencies

Add HyMessage as a dependency to your plugin:

**Gradle (Kotlin DSL)**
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

**Gradle (Groovy)**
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

**Maven**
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

#### Step 2: Install the HyMessage Plugin

You need to install the `hymessage-plugin` mod in your Hytale server's mods directory. The plugin will initialize HyMessage automatically.

**Note:** The `hymessage-plugin` includes `hymessage-common` and handles the initialization of `HyMessageProvider`.

### Option 2: Using HyMessage via HyLib

If you're using [HyLib](https://github.com/tobiasheimboeck/HyLib), HyMessage is already included as a dependency. **You don't need to install the `hymessage-plugin` separately.**

HyLib includes `hymessage-common` in its plugin and initializes HyMessage automatically. Simply use HyMessage's API:

```java
import dev.spacetivity.tobi.hymessage.api.HyMessages;

// HyMessage is already initialized by HyLib
Message message = HyMessages.parse("<red>Hello!</red>");
```

**Benefits:**
- No need to install `hymessage-plugin` separately
- HyLib handles initialization
- Both libraries work together seamlessly

## Module Details

### hymessage-api

Contains:
- `HyMessageApi` - Main API interface
- `HyMessageProvider` - Global access provider
- `HyMessages` - Static facade for easy access
- `MessageParser` - Parser interface
- `HyMessageBuilder` - Builder interface
- `Placeholder` - Placeholder record

**When to use:** Always required - this is the API your code depends on.

### hymessage-common

Contains:
- `HyMessageApiImpl` - API implementation
- `MessageParserImpl` - Parser implementation
- `HyMessageBuilderImpl` - Builder implementation
- `MessageParserConfig` - Internal configuration

**When to use:** Required for runtime. Can be bundled with:
- `hymessage-plugin` (standalone)
- `hylib-plugin` (when using HyLib)

### hymessage-plugin

Contains:
- `HyMessagePlugin` - Hytale plugin that initializes HyMessage
- Includes `hymessage-common` in its JAR

**When to use:** Only needed if you're using HyMessage standalone (without HyLib).

## GitHub Packages Authentication

To access GitHub Packages, you need to authenticate. You have several options:

### Option 1: Environment Variables

Set these environment variables:

```bash
export GITHUB_ACTOR=your-username
export GITHUB_TOKEN=your-token
```

### Option 2: Gradle Properties

Create or edit `~/.gradle/gradle.properties`:

```properties
github.username=your-username
github.token=your-token
```

### Option 3: Project Properties

Add to your `gradle.properties` file in your project root:

```properties
github.username=your-username
github.token=your-token
```

**Note:** Never commit your token to version control! Add `gradle.properties` to `.gitignore` if it contains sensitive information.

## Creating a GitHub Token

1. Go to GitHub Settings → Developer settings → Personal access tokens → Tokens (classic)
2. Click "Generate new token (classic)"
3. Select the `read:packages` scope
4. Generate and copy the token

## Verifying Installation

After adding the dependencies, verify the installation:

```bash
./gradlew dependencies
```

You should see `hymessage-api` and `hymessage-common` in the dependency tree.

## Summary

| Scenario | Dependencies Needed | Plugin Needed |
|----------|-------------------|---------------|
| **Standalone HyMessage** | `hymessage-api` + `hymessage-common` | `hymessage-plugin` |
| **HyMessage via HyLib** | None (HyLib includes it) | `hylib-plugin` only |

## Next Steps

- [Quick Start Guide](Quick-Start) - Get started with HyMessage
- [Basic Usage](Basic-Usage) - Learn the basics
- [Integration with HyLib](Integration-with-HyLib) - Learn about HyLib integration
