# 💬 Dialog Module (`dreamapi-dialog`)

The `dialog` module provides an interactive dialogue engine for building branching conversation trees with NPCs, quest givers, and interactive storylines.

---

## 📦 JitPack Coordinates

```kotlin
implementation("com.github.Dreamin-MC.DreamAPI:dreamapi-dialog:0.6.0")
```

---

## 🎭 `DialogService` Overview

```java
import fr.dreamin.dreamapi.api.dialog.service.DialogService;
import fr.dreamin.dreamapi.plugin.DreamPlugin;

final var dialogService = DreamPlugin.getService(DialogService.class);
```

---

## 🌳 Building a Branching Conversation Tree

Construct conversational nodes with player choices and clickable callback responses:

```java
import fr.dreamin.dreamapi.api.dialog.builder.DialogBuilder;
import fr.dreamin.dreamapi.api.dialog.model.DialogTree;
import net.kyori.adventure.text.Component;
import net.kyori.adventure.text.format.NamedTextColor;

final DialogTree blacksmithConversation = DialogBuilder.create("blacksmith_intro")
    .npcName(Component.text("Master Blacksmith", NamedTextColor.GOLD))
    .startNode("welcome", node -> node
        .text("Greetings traveler! What brings you to my forge today?")
        .addOption("I need to upgrade my sword.", "upgrade_sword")
        .addOption("Just looking around, thank you.", "farewell")
    )
    .addNode("upgrade_sword", node -> node
        .text("A fine weapon! I require 5 Netherite Ingots and 500 gold coins.")
        .addOption("Here are the materials, forge it!", player -> {
            player.sendMessage(Component.text("The blacksmith strikes the anvil...", NamedTextColor.YELLOW));
        })
        .addOption("Too expensive for me.", "welcome")
    )
    .addNode("farewell", node -> node
        .text("Safe travels on your journey!")
        .endConversation()
    )
    .build();

// Start dialogue with player
dialogService.startDialog(player, blacksmithConversation);
```

---

## 🔒 Conditions & Permissions

Dialogue branches can be locked behind quest stages or player attributes:

```java
node.addOption("Secret Mission [Level 50+]", "secret_quest", player -> player.getLevel() >= 50);
```
