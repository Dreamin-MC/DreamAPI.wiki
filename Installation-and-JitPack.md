# 📦 Installation and JitPack Guide

DreamAPI artifacts are published via [JitPack](https://jitpack.io/#Dreamin-MC/DreamAPI). You can import individual decoupled modules or import the umbrella artifact `dreamapi-all` to access the full API suite.

---

## 🧭 Dependency Coordinates

- **JitPack Group:** `com.github.Dreamin-MC.DreamAPI`
- **Artifact Pattern:** `dreamapi-<module>`
- **Umbrella Artifact:** `dreamapi-all`
- **Current Version Tag:** `0.6.0` (or dynamic git branch/tag)

---

## 🐘 Gradle (Kotlin DSL - `build.gradle.kts`)

### 1. Add JitPack Repository

```kotlin
repositories {
    mavenCentral()
    maven("https://jitpack.io")
    maven("https://repo.papermc.io/repository/maven-public/")
}
```

### 2. Configure Java 25 Toolchain

DreamAPI is compiled with and targets Java 25:

```kotlin
java {
    toolchain {
        languageVersion.set(JavaLanguageVersion.of(25))
    }
}
```

### 3. Add Dependencies

#### Option A: Umbrella Artifact (All 21 Modules)
```kotlin
dependencies {
    compileOnly("io.papermc.paper:paper-api:26.1.2.build.+")
    implementation("com.github.Dreamin-MC.DreamAPI:dreamapi-all:0.6.0")
}
```

#### Option B: Granular Modular Dependencies (Recommended for production)
```kotlin
dependencies {
    compileOnly("io.papermc.paper:paper-api:26.1.2.build.+")

    // Core Foundation & IoC
    implementation("com.github.Dreamin-MC.DreamAPI:dreamapi-core:0.6.0")

    // Pick only the feature modules your plugin needs:
    implementation("com.github.Dreamin-MC.DreamAPI:dreamapi-item:0.6.0")
    implementation("com.github.Dreamin-MC.DreamAPI:dreamapi-gui:0.6.0")
    implementation("com.github.Dreamin-MC.DreamAPI:dreamapi-database:0.6.0")
    implementation("com.github.Dreamin-MC.DreamAPI:dreamapi-glowing:0.6.0")
}
```

---

## 🦫 Gradle (Groovy DSL - `build.gradle`)

### 1. Add Repositories

```groovy
repositories {
    mavenCentral()
    maven { url = "https://jitpack.io" }
    maven { url = "https://repo.papermc.io/repository/maven-public/" }
}
```

### 2. Configure Java 25 Toolchain

```groovy
java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(25)
    }
}
```

### 3. Add Dependencies

```groovy
dependencies {
    compileOnly "io.papermc.paper:paper-api:26.1.2.build.+"

    // Modular inclusions
    implementation "com.github.Dreamin-MC.DreamAPI:dreamapi-core:0.6.0"
    implementation "com.github.Dreamin-MC.DreamAPI:dreamapi-item:0.6.0"
    implementation "com.github.Dreamin-MC.DreamAPI:dreamapi-gui:0.6.0"

    // Or the full umbrella library:
    // implementation "com.github.Dreamin-MC.DreamAPI:dreamapi-all:0.6.0"
}
```

---

## 🦅 Apache Maven (`pom.xml`)

### 1. Add JitPack Repository

```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
    <repository>
        <id>papermc</id>
        <url>https://repo.papermc.io/repository/maven-public/</url>
    </repository>
</repositories>
```

### 2. Configure Java 25 Compiler

```xml
<properties>
    <maven.compiler.source>25</maven.compiler.source>
    <maven.compiler.target>25</maven.compiler.target>
    <maven.compiler.release>25</maven.compiler.release>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
</properties>
```

### 3. Add Dependencies

```xml
<dependencies>
    <!-- Paper API -->
    <dependency>
        <groupId>io.papermc.paper</groupId>
        <artifactId>paper-api</artifactId>
        <version>26.1.2.build.+</version>
        <scope>provided</scope>
    </dependency>

    <!-- DreamAPI Core -->
    <dependency>
        <groupId>com.github.Dreamin-MC.DreamAPI</groupId>
        <artifactId>dreamapi-core</artifactId>
        <version>0.6.0</version>
        <scope>compile</scope>
    </dependency>

    <!-- DreamAPI Feature Modules -->
    <dependency>
        <groupId>com.github.Dreamin-MC.DreamAPI</groupId>
        <artifactId>dreamapi-item</artifactId>
        <version>0.6.0</version>
        <scope>compile</scope>
    </dependency>

    <!-- Or Umbrella Dependency -->
    <!--
    <dependency>
        <groupId>com.github.Dreamin-MC.DreamAPI</groupId>
        <artifactId>dreamapi-all</artifactId>
        <version>0.6.0</version>
        <scope>compile</scope>
    </dependency>
    -->
</dependencies>
```

---

## 🔍 Available Module Coordinates Reference

| Module | JitPack Coordinate |
| :--- | :--- |
| **All (Umbrella)** | `com.github.Dreamin-MC.DreamAPI:dreamapi-all:0.6.0` |
| **Core** | `com.github.Dreamin-MC.DreamAPI:dreamapi-core:0.6.0` |
| **NMS** | `com.github.Dreamin-MC.DreamAPI:dreamapi-nms:0.6.0` |
| **Item** | `com.github.Dreamin-MC.DreamAPI:dreamapi-item:0.6.0` |
| **GUI** | `com.github.Dreamin-MC.DreamAPI:dreamapi-gui:0.6.0` |
| **Recipe** | `com.github.Dreamin-MC.DreamAPI:dreamapi-recipe:0.6.0` |
| **Cuboid** | `com.github.Dreamin-MC.DreamAPI:dreamapi-cuboid:0.6.0` |
| **Particle** | `com.github.Dreamin-MC.DreamAPI:dreamapi-particle:0.6.0` |
| **Hologram** | `com.github.Dreamin-MC.DreamAPI:dreamapi-hologram:0.6.0` |
| **Glowing** | `com.github.Dreamin-MC.DreamAPI:dreamapi-glowing:0.6.0` |
| **WorldBorder** | `com.github.Dreamin-MC.DreamAPI:dreamapi-worldborder:0.6.0` |
| **World** | `com.github.Dreamin-MC.DreamAPI:dreamapi-world:0.6.0` |
| **Navigate** | `com.github.Dreamin-MC.DreamAPI:dreamapi-navigate:0.6.0` |
| **Lang** | `com.github.Dreamin-MC.DreamAPI:dreamapi-lang:0.6.0` |
| **Dialog** | `com.github.Dreamin-MC.DreamAPI:dreamapi-dialog:0.6.0` |
| **Skin** | `com.github.Dreamin-MC.DreamAPI:dreamapi-skin:0.6.0` |
| **Database** | `com.github.Dreamin-MC.DreamAPI:dreamapi-database:0.6.0` |
| **HTTP** | `com.github.Dreamin-MC.DreamAPI:dreamapi-http:0.6.0` |
| **Command** | `com.github.Dreamin-MC.DreamAPI:dreamapi-command:0.6.0` |
| **Animation** | `com.github.Dreamin-MC.DreamAPI:dreamapi-animation:0.6.0` |
| **Hooks** | `com.github.Dreamin-MC.DreamAPI:dreamapi-hooks:0.6.0` |

---

## 💡 Packaging & Shading Notes

If your plugin runs as an independent jar on the server:
- If DreamAPI is installed as a server plugin on Paper, you can use `compileOnly` for DreamAPI.
- If you are distributing a standalone plugin that embeds DreamAPI, use `implementation` and shadow/shade the classes:
  ```kotlin
  plugins {
      id("com.gradleup.shadow") version "8.3.6"
  }
  ```
- Always test with `./gradlew check` or `./gradlew build` before deployment.
