# ⚡ Command Module (`dreamapi-command`)

The `command` module provides an annotation-driven command framework built on top of [Cloud Paper](https://github.com/Incendo/cloud). It automates command parsing, tab-completion, permission checks, and argument validation with `@DreamCmd`.

---

## 📦 JitPack Coordinates

```kotlin
implementation("com.github.Dreamin-MC.DreamAPI:dreamapi-command:0.6.0")
```

---

## ✍️ Creating Commands with `@DreamCmd`

Annotate any class with `@DreamCmd` to have `DreamPlugin` discover and register it automatically:

```java
package com.example.plugin.command;

import cloud.commandframework.annotations.Argument;
import cloud.commandframework.annotations.CommandDescription;
import cloud.commandframework.annotations.CommandMethod;
import cloud.commandframework.annotations.CommandPermission;
import cloud.commandframework.annotations.suggestions.Suggestions;
import cloud.commandframework.context.CommandContext;
import fr.dreamin.dreamapi.api.command.annotations.DreamCmd;
import net.kyori.adventure.text.Component;
import net.kyori.adventure.text.format.NamedTextColor;
import org.bukkit.command.CommandSender;
import org.bukkit.entity.Player;
import java.util.List;

@DreamCmd
public final class WarpCommand {

    @CommandMethod("warp <destination>")
    @CommandPermission("myplugin.command.warp")
    @CommandDescription("Teleport to a designated server warp")
    public void onWarp(
        final CommandSender sender,
        @Argument(value = "destination", suggestions = "warpSuggestions") final String destination
    ) {
        if (!(sender instanceof Player player)) {
            sender.sendMessage(Component.text("Only players may warp.", NamedTextColor.RED));
            return;
        }

        player.sendMessage(Component.text("Teleporting to warp: " + destination, NamedTextColor.GREEN));
    }

    @Suggestions("warpSuggestions")
    public List<String> getWarpSuggestions(final CommandContext<CommandSender> ctx, final String input) {
        return List.of("spawn", "shop", "pvp", "dungeon", "crates");
    }
}
```

---

## 🛠️ Registering Commands Manually

If you prefer explicit registration over automated discovery:

```java
@Override
public void onDreamEnable() {
    registerCommand(new WarpCommand());
}
```

---

## 🛡️ Built-in Administration Commands

The command module works in tandem with `dreamapi-core` to provide the server administration suite:
- `/service`: Real-time inspection of active `@DreamAutoService` instances, dependency order, and reload controls (`ServiceCmd`).
- `/debug`: Real-time toggling of verbose debug logging categories (`DebugCmd`).
- `/broadcast`: Context-aware multi-channel broadcast messaging (`BroadcastCmd`).
- `/suggest`: Command framework completion diagnostics (`GlobalSuggestCmd`).
