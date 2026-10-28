# 📥 Installation Guide

This guide helps you add **DreamAPI** to your Minecraft plugin project. For the comprehensive JitPack guide across all 21 modular artifacts, see **[Installation & JitPack](Installation-and-JitPack)**.

---

## Prerequisites

Before installing DreamAPI, ensure you have:

- ☕ **Java 25** (OpenJDK 25 or Temurin 25)
- 🎮 **Paper 26.1.2+** (compatible with 26.2, 26.3, 26.4+)
- 🔨 **Gradle 9+** or **Maven 3.9+**

---

## Quick Maven Installation

```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>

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
</dependencies>
```

---

## Quick Gradle Installation (Kotlin DSL)

```kotlin
repositories {
    mavenCentral()
    maven("https://jitpack.io")
}

dependencies {
    compileOnly("io.papermc.paper:paper-api:26.1.2.build.+")
    implementation("com.github.Dreamin-MC.DreamAPI:dreamapi-core:0.6.0")
}

java {
    toolchain {
        languageVersion.set(JavaLanguageVersion.of(25))
    }
}
```

---

## Quick Gradle Installation (Groovy DSL)

```groovy
repositories {
    mavenCentral()
    maven { url = 'https://jitpack.io' }
}

dependencies {
    compileOnly 'io.papermc.paper:paper-api:26.1.2.build.+'
    implementation 'com.github.Dreamin-MC.DreamAPI:dreamapi-core:0.6.0'
}

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(25)
    }
}
```

---

## Verify Installation

Create a test plugin class extending `DreamPlugin`:

```java
package com.example.myplugin;

import fr.dreamin.dreamapi.plugin.DreamPlugin;

public class MyPlugin extends DreamPlugin {
    @Override
    public void onDreamEnable() {
        getLogger().info("DreamAPI initialized successfully on Java 25!");
    }
}
```

---

## Next Steps

- 📚 Read the **[Quick Start Guide](Quick-Start)**
- 🧠 Learn about **[Basic Concepts](Basic-Concepts)**
- 🏛️ Explore the **[Architecture & Modules](Architecture-and-Modules)**
- 📦 Inspect all **[21 Library Modules](Architecture-and-Modules#the-21-library-modules)**
