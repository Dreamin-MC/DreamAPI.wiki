# 🌐 Multi-Version Support

DreamAPI is engineered to support the evolving Paper ecosystem, specifically targeting Paper **26.1.2+**, **26.2**, **26.3**, and **26.4+** under **Java 25**. This guide details how DreamAPI handles runtime version detection, conditional service loading, and version string normalization.

---

## 🎯 Target Platform Baseline

| Platform | Minimum Version | Recommended Version |
| :--- | :--- | :--- |
| **Paper** | `26.1.2.build.+` | `26.4+` |
| **Java JDK** | Java 25 (LTS) | OpenJDK 25 / Eclipse Temurin 25 |

---

## 🛡️ The `@RequiresVersion` Annotation

DreamAPI provides `fr.dreamin.dreamapi.api.dependency.RequiresVersion` to conditionally restrict classes, interfaces, or `@DreamAutoService` components to specific Paper/Minecraft version ranges.

### Definition

```java
package fr.dreamin.dreamapi.api.dependency;

import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;

@Retention(RetentionPolicy.RUNTIME)
@Target({ElementType.TYPE, ElementType.METHOD})
public @interface RequiresVersion {
    /** Minimum version string (e.g. "26.1.2" or "26.2"). Default is empty (unbounded lower). */
    String min() default "";

    /** Maximum version string (e.g. "26.4"). Default is empty (unbounded upper). */
    String max() default "";
}
```

### Usage Patterns

#### 1. Minimum Version Gate (Open-Ended Upper Bound)
```java
@DreamAutoService
@RequiresVersion(min = "26.2")
public class ModernDisplayEntityService implements DreamService {
    @Override
    public void start() {
        // Only initializes on Paper 26.2 or higher
    }
}
```

#### 2. Exact or Closed Range
```java
@DreamAutoService
@RequiresVersion(min = "26.1.2", max = "26.3")
public class LegacyNmsPacketBridge implements DreamService {
    // Only runs on versions between 26.1.2 and 26.3 inclusive
}
```

#### 3. Maximum Deprecation Bound
```java
@RequiresVersion(max = "26.2.99")
public class DeprecatedFallbackHandler {
    // Disabled once Paper 26.3 or higher is reached
}
```

---

## ⚙️ How `DependencyLoader` Validates Versions

During the plugin bootstrap phase, `DependencyLoader` inside `core` inspects all classes registered or scanned for `@DreamAutoService`:

1. It extracts the running server version from `Bukkit.getServer().getMinecraftVersion()` or Paper's version provider.
2. It evaluates whether the `@RequiresVersion` constraints are met using `DependencyLoader.checkVersion(Class<?>, String)`.
3. If the check returns `false`:
   - The service is skipped from topological sorting and registration.
   - A descriptive log entry is output: `Skipping service MyService: requires Paper [min: 26.2, max: unbounded], running: 26.1.2`.
   - The plugin startup continues without crashing.

---

## 🧮 `VersionUtils` Normalization & SemVer Logic

The utility class `fr.dreamin.dreamapi.api.util.VersionUtils` parses and compares version strings robustly.

### Normalization Logic

Minecraft and Paper versioning formats often include prefixes, build suffixes, or pre-release tags (e.g., `26.4+`, `26.2-rc1`, `26.1.2.build.45`). `VersionUtils` processes these inputs cleanly:

- **Suffix Stripping**: Trailing `+` characters or pre-release qualifiers (`-rc1`, `-SNAPSHOT`) are safely stripped before numeric parsing.
- **Tupling**: Versions are converted to numeric integer arrays `[major, minor, patch]`:
  - `"26.2"` -> `[26, 2, 0]`
  - `"26.1.2"` -> `[26, 1, 2]`
  - `"26.4+"` -> `[26, 4, 0]`
  - `"26.4-rc.1"` -> `[26, 4, 0]`

### Comparison Rules

- `isHigherOrEqual(String current, String required)`: Returns `true` if `current >= required`.
- `isWithinRange(String current, String min, String max)`:
  - If `min` is non-empty, checks `current >= min`.
  - If `max` is non-empty, checks `current <= max`.
  - If `max` is empty or blank, it is treated as **unbounded** (`+infinity`), returning `true` for all versions satisfying `min`.

### Practical Usage Example

```java
import fr.dreamin.dreamapi.api.util.VersionUtils;
import org.bukkit.Bukkit;

final var serverVersion = Bukkit.getServer().getMinecraftVersion();

if (VersionUtils.isHigherOrEqual(serverVersion, "26.3")) {
    // Leverage Paper 26.3+ specific features
} else {
    // Fall back to 26.1.2 compatible logic
}
```

---

## 🚀 Best Practices for Multi-Version Plugins

1. **Avoid Hardcoded NMS Imports**: Rely on DreamAPI's `dreamapi-nms` or `dreamapi-visual` abstractions instead of calling internal server packets directly.
2. **Use `@RequiresVersion` on Specialized Adapters**: Implement interface adapters for each major Paper minor release and mark them with `@RequiresVersion`.
3. **Graceful Fallbacks**: If a service is gated by version, design dependent services to handle an optional service gracefully or query `DreamAPI.hasService(...)`.
