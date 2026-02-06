# Installation

This guide explains how to set up and use HyMessage in your project.

## Prerequisites

- **Java 21+**
- **Gradle 8.0+**
- **GitHub Personal Access Token** (for GitHub Packages access)
- **Hytale Server** (for Hytale modules)

## Architecture Overview

HyMessage is designed as a **standalone Hytale mod** that can be used independently or as a dependency for other plugins like HyLib.

**Important:** 
- If you're using [HyLib](https://github.com/tobiasheimboeck/HyLib), HyMessage is already included. You don't need to install anything - just use the API directly. See [Integration with HyLib](Integration-with-HyLib) for details.
- If you use **HyMessage standalone**, you need to install the `hymessage-plugin` mod on your server.
- `hymessage-common` contains the implementation and can be bundled with either:
  - `hymessage-plugin` (standalone usage)
  - `hylib-plugin` (when using HyLib)

## Step 1: Add GitHub Packages Repository

Add the GitHub Packages repository to your `build.gradle.kts`:

```kotlin
repositories {
    mavenCentral()
    
    // Hytale Maven Repositories
    maven {
        name = "hytale-release"
        url = uri("https://maven.hytale.com/release")
    }
    maven {
        name = "hytale-pre-release"
        url = uri("https://maven.hytale.com/pre-release")
    }
    
    // GitHub Packages Repository
    maven {
        name = "GitHubPackages"
        url = uri("https://maven.pkg.github.com/tobiasheimboeck/HyMessage")
        credentials {
            username = project.findProperty("github.username") as String? 
                ?: System.getenv("GITHUB_ACTOR")
            password = project.findProperty("github.token") as String? 
                ?: System.getenv("GITHUB_TOKEN")
        }
    }
}
```

**Important:** Replace `tobiasheimboeck/HyMessage` with the actual owner/repository name if different.

## Step 2: Set Up Authentication

**Important:** GitHub Packages requires authentication even for public packages. **Each user needs to create their own GitHub token** - tokens cannot be shared. This is a GitHub design decision, not a HyMessage requirement.

### Create Your GitHub Token

1. Go to [GitHub Settings > Developer settings > Personal access tokens](https://github.com/settings/tokens)
2. Click "Generate new token (classic)"
3. Give it a name (e.g., "HyMessage Packages")
4. Select the `read:packages` permission
5. Click "Generate token"
6. Copy the token (starts with `ghp_`) - **you won't see it again!**

### Configure Your Project

Create a `gradle.properties` file in the project root:

```properties
github.username=your-github-username
github.token=ghp_your_personal_access_token_here
```

**Important:** 
- `gradle.properties` should be in `.gitignore` and **never committed**!
- Each developer needs their own token

**Note:** Even though the HyMessage repository is public, GitHub Packages requires authentication for all package downloads. Each developer needs their own token with `read:packages` permission.

## Step 3: Add Dependencies

### Option A: Using HyMessage Standalone

If you want to use HyMessage independently (without HyLib), add these dependencies:

```kotlin
dependencies {
    // HyMessage API (always required)
    implementation("dev.spacetivity.tobi.hymessage:hymessage-api:VERSION")
    
    // HyMessage Common - Only needed if hymessage-plugin is NOT installed on the server
    // If the plugin is installed, you only need hymessage-api
    // implementation("dev.spacetivity.tobi.hymessage:hymessage-common:VERSION")
    
    // Hytale Server
    compileOnly("com.hypixel.hytale:Server:2026.01.27-734d39026")
}
```

**Important:** 
- If you have the `hymessage-plugin` installed on your server, you **only need** `hymessage-api`. The plugin already provides `hymessage-common`.
- Only add `hymessage-common` if you're running HyMessage without the plugin.

**Replace `VERSION`** with the desired version (e.g., `1.0-SNAPSHOT`).

Available versions can be found at:
`https://github.com/tobiasheimboeck/HyMessage/packages`

### Option B: Using HyMessage via HyLib

If you're using [HyLib](https://github.com/tobiasheimboeck/HyLib), HyMessage is already included as a dependency. **You don't need to add HyMessage dependencies** - HyLib handles everything.

Simply use HyMessage's API:

```java
import dev.spacetivity.tobi.hymessage.api.HyMessages;

// HyMessage is already initialized by HyLib
Message message = HyMessages.parse("<red>Hello!</red>");
```

See [Integration with HyLib](Integration-with-HyLib) for more details.

## Step 4: Synchronize Project

After adding the dependencies:

1. **Gradle Sync** (in your IDE)
2. Or manually: `./gradlew build --refresh-dependencies`

## Step 5: Install Plugin (Standalone Only)

If you're using HyMessage standalone (not via HyLib), you need to install the `hymessage-plugin` mod in your Hytale server's mods directory. The plugin will initialize HyMessage automatically.

**Note:** If you're using HyLib, skip this step - HyLib includes `hymessage-common` and handles initialization.

## Complete Example

Here is a complete `build.gradle.kts` example for standalone usage:

```kotlin
plugins {
    id("java")
    id("java-library")
}

group = "your.plugin.package"
version = "1.0.0"

repositories {
    mavenCentral()
    
    maven {
        name = "hytale-release"
        url = uri("https://maven.hytale.com/release")
    }
    maven {
        name = "hytale-pre-release"
        url = uri("https://maven.hytale.com/pre-release")
    }
    maven {
        name = "GitHubPackages"
        url = uri("https://maven.pkg.github.com/tobiasheimboeck/HyMessage")
        credentials {
            username = project.findProperty("github.username") as String? 
                ?: System.getenv("GITHUB_ACTOR")
            password = project.findProperty("github.token") as String? 
                ?: System.getenv("GITHUB_TOKEN")
        }
    }
}

dependencies {
    // HyMessage API
    implementation("dev.spacetivity.tobi.hymessage:hymessage-api:1.0-SNAPSHOT")
    // Note: hymessage-common is not needed if hymessage-plugin is installed on the server
    
    // Hytale Server
    compileOnly("com.hypixel.hytale:Server:2026.01.27-734d39026")
}

java {
    toolchain {
        languageVersion.set(JavaLanguageVersion.of(21))
    }
}
```

## Next Steps

After installation:

1. [Quick Start Guide](Quick-Start) - Get started with HyMessage
2. [Basic Usage](Basic-Usage) - Learn the basics
3. [Formatting Tags](Formatting-Tags) - Learn about all available tags
4. [Integration with HyLib](Integration-with-HyLib) - Learn about HyLib integration

## Troubleshooting

### "Could not resolve dependency"

- Make sure you have created your own GitHub token (each user needs their own)
- Verify the token has the `read:packages` permission
- Check if the repository name is correct (`tobiasheimboeck/HyMessage`)
- Try `./gradlew build --refresh-dependencies`

### "Authentication failed"

- Check your `gradle.properties` or environment variables
- Make sure you're using your own token (not someone else's)
- Verify the token hasn't expired
- Token must start with `ghp_`
- Make sure `gradle.properties` is in the correct location (project root)

### "Package not found"

- Check if the version exists: `https://github.com/tobiasheimboeck/HyMessage/packages`
- Verify your token has `read:packages` permission
- Make sure you're authenticated correctly

### "Why do I need a token for a public repository?"

This is a GitHub Packages limitation - even public packages require authentication. Each developer needs to create their own token with `read:packages` permission. This is a one-time setup per developer.

### "Do I need to install hymessage-plugin if I'm using HyLib?"

No! If you're using HyLib, you don't need to install `hymessage-plugin` separately. HyLib includes `hymessage-common` and handles initialization automatically. Just use the API directly.
