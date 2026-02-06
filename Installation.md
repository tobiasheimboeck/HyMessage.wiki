# Installation

Install HyMessage in your Hytale plugin project.

## Prerequisites

- Java 21 or higher
- Gradle or Maven build system
- Access to GitHub Packages (for authentication)

## Gradle (Kotlin DSL)

Add the repository and dependencies to your `build.gradle.kts`:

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

## Gradle (Groovy)

Add to your `build.gradle`:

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

## Maven

Add to your `pom.xml`:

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

## Next Steps

- [Quick Start Guide](Quick-Start) - Get started with HyMessage
- [Basic Usage](Basic-Usage) - Learn the basics
